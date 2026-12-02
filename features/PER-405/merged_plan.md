# Merged plan — PER-405

Execution order (1 ticket(s)):

1. `PER-405`

Specs (1): `specs/PER-405.md`

---

## Spec `specs/PER-405.md`

# Tech stub: PER-405 Product Comparison in the storefront

- Ticket: PER-405
- Repo: `medusa-appli` (base branch `develop`, remote `https://github.com/pavithrachandran70/medusa`)
- Backend change: none. The feature adds browser state, one new page, and reads the existing store API.

## Stack

`repo-context/medusa-appli.md` does not state a stack. Its test and lint commands are empty. The points below come from the repo tree and outline and are not confirmed by `repo-context`.

- **Language:** TypeScript. The tree has `_tsconfig.base.json`, `eslint.config.mjs` and many `.ts` and `.tsx` files.
- **Workspace:** yarn workspaces (`.yarnrc.yml`, `.yarn/releases/yarn-4.18.1.cjs`). Release notes use `.changeset/`.
- **Unit tests:** `jest.config.js` and `define_jest_config.js` at the root. `packages/admin/*` also uses vitest.
- **Integration tests:** `integration-tests/http` and `integration-tests/modules`.
- **UI framework for the storefront:** not stated. `packages/admin/dashboard` uses React (`.tsx`), so this stub assumes React and `.tsx` for UI files. Verify before the LLD.
- **Test and lint commands:** empty in `repo-context`. The LLD must read them from the root `package.json` and must not guess them.

## Where the storefront code lives

- The visible repo tree has no storefront application and no product card component. It shows the backend packages, `packages/admin/dashboard` (the admin app), `packages/medusa` (the store API routes) and `www` (the docs app).
- The tree list stops at 1000 files, and the dashboard files fill most of it. A storefront could exist outside the visible part.
- **Decision (same as the HLD):** put the new compare code under a storefront root named `storefront/`.
- **Check before any UI work:** search the repo for the product card component and the product detail page.
  - If a storefront exists, use its root and keep the sub-paths below.
  - If none exists in `medusa-appli`, the UI stories are blocked (see Risks).
- `.changeset/wishlist-*.md` and `integration-tests/http/__tests__/wishlist/store/wishlist.spec.ts` show that store-facing features are already added in this repo. They are a pattern reference only. Verify whether they contain storefront code.

## Compare state

```ts
type CompareState = {
  version: 1
  ids: string[] // product ids, insertion order, no duplicates, length <= 4
}

type AddResult = "added" | "duplicate" | "limit_reached"

interface CompareStore {
  getIds(): string[]
  has(productId: string): boolean
  add(productId: string): AddResult
  remove(productId: string): void
  clear(): void
  subscribe(listener: () => void): () => void
}
```

Constants:

- `COMPARE_LIMIT = 4`
- `COMPARE_STORAGE_KEY = "medusa_compare_products"`

Rules:

- The state holds product ids only. Price and availability are loaded fresh on the page.
- `add` checks in this order:
  1. If the id is already in `ids`, return `duplicate`. This holds at 4 products too.
  2. Else if `ids.length >= COMPARE_LIMIT`, return `limit_reached`.
  3. Else append the id and return `added`.
- `remove` of an id that is not in the list does nothing.
- `clear` sets `ids` to an empty list.

## Browser storage contract

- **Storage:** `localStorage`.
- **Key:** `medusa_compare_products`.
- **Value:** JSON text of `CompareState`, for example `{"version":1,"ids":["prod_1","prod_2"]}`.
- **Writes:** after every `add`, `remove` and `clear` that changes the list. `clear` writes an empty `ids` list, so removed products do not return (AC8).
- **Reads:** on the client only, never during server rendering. Components show the empty list until the client has read the key.
- **Invalid input** resets the list to empty and does not throw. It means any of these:
  - the text is not valid JSON;
  - `version` is not `1`;
  - `ids` is not an array of strings.
- **On load:** remove duplicate ids, then keep the first 4.
- **Storage unavailable or write throws:** keep the list in memory for the page session and do not throw.
- **Other tabs:** listen to the `storage` event for this key and reload the list.
- **Scope:** per browser. Another browser or device starts empty.

## Existing store API used

The comparison page calls `GET /store/products`. `packages/medusa` serves it. Call it through `@medusajs/js-sdk` (`packages/core/js-sdk`) or the storefront's own client. Verify the call shape in `packages/core/js-sdk`.

**Request**

- Filter with the `id` query parameter (a list of the stored ids).
- Send the publishable key header, as other store routes require.
- Send `region_id` so `calculated_price` is returned. Use the region the storefront already uses. Verify in the storefront.
- Request these fields:
  `id`, `title`, `handle`, `thumbnail`, `images.url`, `variants.id`, `variants.title`, `variants.options.value`, `variants.options.option.title`, `variants.calculated_price`, `variants.inventory_quantity`, `variants.manage_inventory`, `variants.allow_backorder`.
- Verify the exact field names against the store product type in `packages/core/types` and the route in `packages/medusa`. The existing test `integration-tests/http/__tests__/product/store/product.spec.ts` shows real responses. `inventory_quantity` is returned only for a publishable key linked to a sales channel.

**Display mapping (`CompareProductView`)**

| Page field | Source |
|---|---|
| Image | `thumbnail`, else the first `images[].url`, else a placeholder image |
| Title | `title` |
| Price | Lowest `variants[].calculated_price.calculated_amount` with its `currency_code`. Show "from" when variant prices differ. Show a "no price" text when no variant has a price. |
| Variants | `variants[]`: each `title` with its option values. When `variants` is empty, show a "no variants" message, never a blank area. |
| Availability | Derived, see below |

**Availability rule**

- A variant is available when `manage_inventory` is `false`, or `allow_backorder` is `true`, or `inventory_quantity > 0`.
- A product is available when at least one variant is available.
- A product with no variants is unavailable.
- An unavailable product stays on the page and shows "Unavailable".

## Stored products that no longer exist

- The API omits a deleted, unpublished or sales-channel-hidden product. The page leaves it out and shows no error for the rest of the list (AC5).
- After a successful response, the page calls `remove` for each stored id that is not in the response. The slot is freed and storage keeps no dead ids.
- If the request fails, the page shows one error message with a retry control. It does not call `remove`, so the stored list stays unchanged.
- Products appear in the order of `ids`, not in the response order.
- The list holds at most 4 ids, so one request is enough.

## File touch list

The storefront root is not confirmed (see above). Paths under `storefront/` are **new**. Adjust the root and the page path to the real storefront routing convention. Verify extensions against the real framework.

**New files**

| Path | Purpose |
|---|---|
| `storefront/src/lib/compare/constants.ts` | `COMPARE_LIMIT`, `COMPARE_STORAGE_KEY` |
| `storefront/src/lib/compare/compare-store.ts` | Pure store logic and `localStorage` access, no UI imports |
| `storefront/src/lib/compare/use-compare.tsx` | Hook or provider that exposes the store and re-renders on change |
| `storefront/src/lib/compare/fetch-compare-products.ts` | Calls `GET /store/products`, maps to `CompareProductView`, derives availability |
| `storefront/src/components/compare/compare-button.tsx` | Compare button, prop `productId: string`. Shows an "added" state and the limit-reached message. |
| `storefront/src/pages/compare/index.tsx` | Comparison page: columns, empty state, per-product remove, Clear All, error with retry |
| `storefront/src/lib/compare/__tests__/compare-store.spec.ts` | Unit tests for the store and storage |
| `storefront/src/lib/compare/__tests__/fetch-compare-products.spec.ts` | Unit tests for the mapping and the availability rule |

**Existing files to change (not in the visible tree)**

- The product card component: render `compare-button` (AC1).
- The product detail page: render `compare-button` (AC1).

The LLD names both from the real storefront tree. Each change is one import and one element, with no other edits.

**Not touched**

- `packages/medusa`, `packages/modules/*`, `packages/core/*`. No new route, module, table or migration, and no OAS change.
- If the storefront is a separate package, add a `.changeset/` entry only if the storefront package is published. Verify.

## Tests (aligned to the 8 acceptance criteria)

| AC | Test target |
|---|---|
| AC1 | `compare-button` renders on a product card and on the detail page |
| AC2 | Fourth product is added. A fifth, different product returns `limit_reached`, the list stays at 4, and the message shows. |
| AC3 | Repeated add returns `duplicate` and changes nothing, including with 4 products in the list |
| AC4 | Page shows one column per stored product. Empty list shows the empty state and no columns. |
| AC5 | Page shows image, title, price, variants and availability. Covers an unavailable product, a product with no variants, and a stored id missing from the response. |
| AC6 | Remove one product leaves the others. The removed product can be added again. |
| AC7 | Clear All empties the list and the page shows the empty state |
| AC8 | A reload keeps the same ids. Removal and Clear All persist. Invalid stored data resets to empty. |

## Risks

1. **No storefront in the repo (high).** The tree shows no storefront and no product card. The Compare button stories would be blocked if none exists. Confirm the location first. `compare-store.ts` and `fetch-compare-products.ts` have no UI code, so they move to the real storefront unchanged.
2. **UI framework unknown (medium).** `repo-context` gives no stack. React and `.tsx` are assumed. Confirm file extensions and the router path.
3. **Inventory fields may be absent (medium).** Without a publishable key linked to a sales channel, `inventory_quantity` is missing. Every variant with managed inventory would then show as unavailable. Verify in a real response and add a test.
4. **Price needs a region (medium).** Without `region_id`, `calculated_price` is empty and the page shows "no price". Pass the storefront's current region.
5. **Test and lint commands unknown (medium).** Both are empty in `repo-context`. Read them from the root `package.json`.
6. **Storage unavailable (low).** `localStorage` can be blocked, full or disabled. The store falls back to memory and AC8 does not hold in that case.
7. **Server rendering mismatch (low).** Reading storage on the client only avoids a hydration mismatch. The button may flicker once from "not added" to "added".
8. **Stale ids (low).** A product can be deleted between visits. The cleanup rule above handles it.

## Decisions carried from the HLD

- Store `{ version: 1, ids }` in `localStorage` under `medusa_compare_products`, ids only.
- No backend change. Use the existing `GET /store/products`.
- `add` checks duplicate before limit.
- Availability is derived in the storefront from `manage_inventory`, `allow_backorder` and `inventory_quantity`.
- Logic lives in `storefront/src/lib/compare/` with no UI imports.
- Missing products are dropped only after a successful response. A failed request keeps the list.

---

# Story summaries

- `01-medusa-appli`: Story 01-medusa-appli: Compare list persists in the browser and can be shared with components
- `02-medusa-appli`: Story 02-medusa-appli: Compare product data loads from the store API with display fields and availability
- `03-medusa-appli`: Story 03-medusa-appli: Compare button on product cards and the product detail page
- `04-medusa-appli`: Story 04-medusa-appli: Comparison page with remove and Clear All

---

_Single-ticket pack: order is trivial (no multi-split)._
