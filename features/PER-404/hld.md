# HLD: Product Comparison (PER-404)

## 1. Summary

Customers add up to 4 products to a comparison from product cards and product detail pages. They view the products side by side on a dedicated comparison page and remove them individually or with Clear All. The selection persists in browser storage on the same browser.

The design rests on four decisions:

1. **Client-only state.** The selection is a list of product IDs held in a small client store, mirrored to browser `localStorage`. No server model, no Store API route, and no database change.
2. **IDs only in storage.** Product data (image, title, price, variants, availability) is always fetched fresh for the comparison page from the existing Store API. A stored selection therefore never shows stale prices or stock.
3. **No Store API additions expected.** The existing `GET /store/products` is expected to return everything AC5 needs. This must be verified (see §6).
4. **Where the UI lives.** The repo map shows no storefront package. This HLD places the feature in one new workspace package, split into a framework-agnostic core and thin React bindings. This is a provisional decision, pending the TPM gate on open question 1 (§9).

## 2. Scope and AC coverage

| AC | Outcome | Where it is satisfied |
|----|---------|-----------------------|
| AC1 | Compare button on each product card (and on product detail pages, per the requirements clarification) | `CompareButton` bound to the store (§5.3) |
| AC2 | At most 4 products; a fifth is refused with feedback | `add` returns `limit_reached` (§5.1) |
| AC3 | No duplicates | `add` returns `duplicate`; the comparison is unchanged (§5.1) |
| AC4 | Dedicated page; empty state when nothing is selected | `ComparePage` (§5.3) |
| AC5 | Image, title, price, variants, availability per product | Fetch contract (§6) and display rules (§5.3) |
| AC6 | Remove individual products | `remove(productId)` (§5.1) |
| AC7 | Clear All | `clear()` (§5.1) |
| AC8 | Selection persists on the same browser | Storage schema (§4) |

Out of scope, as in the requirements: cross-device sharing, account-bound comparison, additional comparison fields, and any change to the admin dashboard.

## 3. Architecture

### 3.1 Where the UI lives (decision)

Findings from the repo map:
- It lists no storefront package. Packages cover the core, admin, modules, plugins, the design system and `www`.
- `packages/admin/dashboard` and `packages/design-system/ui` show that React and TypeScript are already used in the monorepo.
- `packages/core/js-sdk` (`@medusajs/js-sdk`) is the client for the Store API, and `packages/core/types` (`@medusajs/types`) provides `HttpTypes`.

Decision: add a **new** workspace package `packages/storefront/compare`, private and unpublished. It contains:
- `src/core/*`: no framework dependency. It holds the constants, storage adapter, store and data-fetch helper.
- `src/react/*`: React bindings (`useCompare`, `CompareButton`, `ComparePage`).

The host storefront decides the route path and mounts the components. A separate storefront repo or starter can consume the same package, or reuse the core and replace the bindings. The core is isolated from the UI so the answer to open question 1 does not force a rewrite.

Verify in the root `package.json` that the `workspaces` globs cover `packages/storefront/*`. If not, add that glob.

### 3.2 Component view

```mermaid
flowchart LR
  Card[Product card] --> CB[CompareButton]
  PDP[Product detail page] --> CB
  CB --> Hook[useCompare]
  CP[ComparePage] --> Hook
  Hook --> Store[CompareStore]
  Store <--> LS[(localStorage<br/>medusa:compare)]
  CP --> Fetch[fetchCompareProducts]
  Fetch --> SDK[js-sdk store.product.list]
  SDK --> API[GET /store/products]
```

### 3.3 Boundaries and rules

- `core` never imports from `react`. `react` is the only layer that touches React.
- Only `src/core/storage.ts` touches `window.localStorage`.
- Only `src/core/fetch-compare-products.ts` calls the Store API.
- The store holds IDs and a version. It never holds product data.

## 4. Client state and browser-storage schema

### 4.1 Storage

| Item | Value |
|------|-------|
| Storage | `window.localStorage` (same browser, survives restarts; no server involvement) |
| Key | `medusa:compare` |
| Schema version | `1` |

Stored value (JSON):

```json
{
  "version": 1,
  "items": [
    { "productId": "prod_01...", "addedAt": 1735689600000 }
  ]
}
```

- `items` is ordered by insertion, and the comparison page shows columns in that order.
- `addedAt` is a millisecond timestamp, kept for ordering and diagnostics only.
- Product handle, title and price are **not** stored.

### 4.2 Read and validation rules

Read and validation rules are applied on load and whenever another tab changes the key:

1. If the key is missing, unparsable, or not an object with `items` as an array, treat it as an empty comparison. Do not throw.
2. If `version` is not `1`, treat it as empty. Future schema bumps add a migration step keyed on `version`. Until one exists, unknown versions are discarded.
3. Drop entries without a non-empty string `productId`.
4. Drop duplicate `productId`s, keeping the first.
5. Truncate to the first 4 entries.

### 4.3 Write rules and failures

- Every successful `add`, `remove` or `clear` writes the full object synchronously.
- If `localStorage` is unavailable or throws (private mode, quota, blocked storage), the store keeps working **in memory** for the page session. AC8 cannot be met in that case, and the user is not shown an error.
- A `storage` event listener refreshes the in-memory store when another tab changes `medusa:compare`. Tabs on the same browser therefore stay consistent.

### 4.4 Store contract (`CompareStore`, framework-agnostic)

State: `items: ReadonlyArray<{ productId: string; addedAt: number }>`.

| Operation | Behaviour |
|-----------|-----------|
| `add(productId)` | Returns `"added"` if the product is new and there are fewer than 4 items. Returns `"duplicate"` and leaves state unchanged if the ID is present, even when the comparison is full. Returns `"limit_reached"` and leaves state unchanged if there are already 4 items and the ID is new. |
| `remove(productId)` | Removes the entry if present. Otherwise a no-op. Frees a slot. |
| `clear()` | Empties `items`. |
| `has(productId)` | True if the ID is selected. |
| `subscribe(listener)` | Notifies on change, including `storage` events. It is compatible with React `useSyncExternalStore`. |

The duplicate check runs before the limit check. This matches the AC3 clarification that a duplicate attempt does not count toward the limit. The 4-item limit is the constant `MAX_COMPARE_ITEMS = 4`.

## 5. Behaviour per entry point

### 5.1 Compare button (AC1, AC2, AC3)

- It renders on every product card and on the product detail page. It takes the product `id`, and the same component serves both places.
- Compare button state (decision on requirements open question 5):
  - If the product is not selected, the button reads "Compare" and clicking calls `add`.
  - If the product is selected, the button shows a selected state ("In comparison", `aria-pressed="true"`). Clicking does not change the selection (no toggle-off), which makes the AC3 rule visible. The user removes a product from the comparison page, or via the page's remove control.
- `"limit_reached"` shows a visible, non-blocking message that the 4-product limit has been reached. The message text is a UI/LLD detail. The refusal is never silent.
- `"duplicate"` produces no change in the list and no error.

### 5.2 Remove and Clear All (AC6, AC7)

- Each column has a remove control that calls `remove(productId)`.
- Clear All appears when at least one item is selected and calls `clear()`.
- After either operation, the next page render reads the store. An empty store shows the empty state.

### 5.3 Comparison page (AC4, AC5)

- **Empty state:** if `items` is empty, show a message that no products are selected, with no product columns. Optionally link back to the product listing.
- **Fetch:** with 1 to 4 IDs, call the data contract in §6. Show a loading state until it resolves. On a request failure, show an error with retry. Do not alter the stored selection.
- **Columns:** one column per item, in `items` order.
- **Display rules:**
  - Image: the product `thumbnail`. If missing, show a placeholder so the column layout stays aligned.
  - Title: `title`.
  - Price: the lowest `calculated_price` among variants, shown with currency. If no variant has a price, show a dash.
  - Variants: list every variant with its title and option values (decision on requirements open question 3).
  - Availability (decision on open question 4): show "In stock" or "Out of stock" only, with no stock quantities. A variant is available if `manage_inventory` is false, or `allow_backorder` is true, or `inventory_quantity > 0`. A product is "In stock" if any variant is available.
  - A missing value in one column does not affect the others.
- **Persisted product no longer available (decision on open question 2):** an ID that the API does not return (unpublished, deleted, or outside the sales channel) is shown as an "unavailable" column. That column has no product data and keeps its remove control. The other columns render normally. The unavailable entry **counts toward the 4-product limit** until the customer removes it or uses Clear All. It is never dropped automatically, so persisted state changes only by explicit customer actions (AC8).

## 6. Product data contract

The comparison page uses `sdk.store.product.list` from `@medusajs/js-sdk`, which calls `GET /store/products`. The SDK instance and the current `region_id` are supplied by the host. The core does not create an SDK or choose a region.

Request parameters (field names are to be checked against the real Store API, see below):

| Parameter | Value |
|-----------|-------|
| `id` | The selected product IDs (at most 4) |
| `region_id` | Supplied by the host, so `calculated_price` is computed |
| `limit` | 4 |
| `fields` | Includes `id`, `title`, `handle`, `thumbnail`, the options and option values, and the variants with their options, `calculated_price`, `manage_inventory`, `allow_backorder` and `inventory_quantity` |

`fetchCompareProducts(sdk, ids, regionId)` returns `{ products: HttpTypes.StoreProduct[]; missingIds: string[] }`. It re-orders products to match `ids`, and any requested ID that was not returned goes into `missingIds`. The page renders `missingIds` as unavailable columns.

**Store API: additions needed? Expected no, verify before build.** The ticket's data needs (image, title, price, variants, availability) are fields on the standard Store product resource. This section was written without access to the route code, so the dev must confirm each of the following in `packages/medusa/src/api/store/products` (the route, its query-config and validators):
1. The `id` array filter is accepted.
2. The listed `fields`, including variant options, are allowed by the store query config.
3. `inventory_quantity` is returned for store requests. In Medusa v2 it generally requires a publishable API key that carries a sales channel and an explicit `+variants.inventory_quantity` field, but verify.
4. `calculated_price` is returned when `region_id` is passed.

If any check fails, the fallback is a minimal change to the store product allowed-fields config, not a new route. That change would then be added to the breakdown as a separate story. A new endpoint is explicitly not planned.

## 7. File plan (all new, marked with the package location)

All paths are new files. Exact contents belong to the story LLDs.

| Path | Purpose |
|------|---------|
| `packages/storefront/compare/package.json` | Private package, depends on `@medusajs/js-sdk` and `@medusajs/types`; React as a peer dependency |
| `packages/storefront/compare/tsconfig.json` | TypeScript config, extending the repo base (`_tsconfig.base.json`) |
| `packages/storefront/compare/src/index.ts` | Public exports |
| `packages/storefront/compare/src/core/constants.ts` | `COMPARE_STORAGE_KEY`, `MAX_COMPARE_ITEMS`, `COMPARE_SCHEMA_VERSION` |
| `packages/storefront/compare/src/core/types.ts` | `CompareItem`, `StoredCompare`, `AddResult` |
| `packages/storefront/compare/src/core/storage.ts` | Read/validate/write with the §4 rules and the in-memory fallback |
| `packages/storefront/compare/src/core/compare-store.ts` | `CompareStore` (§4.4) |
| `packages/storefront/compare/src/core/fetch-compare-products.ts` | Data contract of §6 |
| `packages/storefront/compare/src/react/use-compare.ts` | `useCompare` over `useSyncExternalStore` |
| `packages/storefront/compare/src/react/compare-button.tsx` | `CompareButton` (§5.1) |
| `packages/storefront/compare/src/react/compare-page.tsx` | `ComparePage` (§5.2, §5.3) |

No existing file is modified, except possibly the root `package.json` workspaces globs (§3.1). The test file layout and runner are set in the test design. Verify the test setup in a sibling package (for example `packages/admin/dashboard`) rather than assuming one.

## 8. Coverage of the proposed ticket

PER-404 is a single proposed ticket covering AC1 to AC8. The expected story split (finalised in the breakdown) follows the layer order:

1. State and persistence: §4 and `core/*`. This covers AC2, AC3 and AC8.
2. Compare button on cards and detail pages: `react/compare-button.tsx`. This covers AC1, AC2 and AC3.
3. Comparison page with remove and Clear All: `react/compare-page.tsx` and `fetch-compare-products.ts`. This covers AC4, AC5, AC6 and AC7.

Schema and API notes: there is no database schema, no migration and no new API. The only data contracts are the `localStorage` schema (§4.1) and the Store API read (§6).

Edge cases carried from the requirements, each as a clarification of an existing AC:
- Fifth product: AC2, `limit_reached`.
- Duplicate: AC3, `duplicate`.
- Empty comparison page: AC4 and AC7, §5.3.
- Persisted product no longer available: AC8, §5.3.
- Product with a missing field such as no image: AC5, §5.3.

## 9. ADRs

### ADR-1: Store IDs only, fetch fresh
- **Decision:** persist `productId` and `addedAt`. Fetch all display data when the page renders.
- **Alternative rejected:** snapshotting title, price and image in storage. It is simpler offline, but prices and stock go stale and the schema grows.
- **Consequence:** the comparison page needs a network call, and the unavailable-product case exists (§5.3).

### ADR-2: `localStorage`, not a cookie or server state
- **Decision:** use `localStorage` under one key.
- **Rationale:** AC8 asks for persistence per browser with no sharing. `localStorage` fits this and requires no backend work.
- **Consequence:** no persistence across devices, and no persistence when storage is blocked (§4.3).

### ADR-3: Framework-agnostic core with thin React bindings in a new package
- **Decision:** `packages/storefront/compare` with `core` and `react`.
- **Rationale:** no storefront package exists, and the host framework is unconfirmed. The core can be reused or the bindings swapped.
- **Revisit:** if the TPM gate confirms an external storefront repo, only the `react` layer and the host mounting move.

### ADR-4: Reuse the existing Store API
- **Decision:** read through `GET /store/products` with explicit `fields`. No new route.
- **Consequence:** depends on the checks in §6, which must be confirmed before story 3 is built.

### ADR-5: Version field in the stored value
- **Decision:** `version: 1` is included in the stored object from the start.
- **Consequence:** unknown versions are discarded (§4.2) until a migration is written.

## 10. Risks and open items

| Risk / open item | Mitigation |
|------------------|------------|
| **The storefront location is unconfirmed (requirements open question 1).** The package location is provisional. | Resolve at the TPM gate. The core/bindings split limits the rework to the bindings (ADR-3). |
| The Store API field assumptions in §6 (the `id` filter, `inventory_quantity`, `calculated_price`) may not hold. | Verify in `packages/medusa/src/api/store/products` before story 3. The fallback is an allowed-fields change, tracked as its own story. |
| Prices depend on the region, and the page cannot compute them alone. | The host passes `region_id` (§6). The LLD defines what happens when it is absent. |
| `localStorage` is blocked or full. | In-memory fallback (§4.3). AC8 is not met in that case, and this is documented rather than hidden. |
| A stale or corrupted stored value breaks the page. | Defensive read rules (§4.2). |
| Unavailable products occupy the 4-product limit. | A deliberate choice (§5.3). The customer can remove them or use Clear All. |
| The product's workspace and test setup are not confirmed. The `repo-context` test and lint commands are empty. | Check the root `package.json` and a sibling package. Record the commands in the LLD. |

## 11. Consistency notes for downstream artifacts

- AC1 to AC8 keep the requirements wording and count (8 ACs).
- The limit is 4 everywhere. It is the constant `MAX_COMPARE_ITEMS`.
- The storage key is `medusa:compare` and the schema version is `1`.
- `add` results are `added`, `duplicate` and `limit_reached`, and the story LLDs and tests should use these names.
- Decisions made here on the requirements open questions: 2 (unavailable products are shown, count toward the limit, and are removable), 3 (all variants listed with option values), 4 (in stock or out of stock only), 5 (selected state, no toggle).
