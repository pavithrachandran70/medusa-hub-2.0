# HLD

Ticket: PER-405, Product Comparison in the storefront. Repo: `medusa-appli`. This feature needs no backend change. It adds browser state and one new page. It reads existing store API data.

## Components

### Where the storefront code lives

- `medusa-appli` is the Medusa monorepo (TypeScript, yarn workspaces).
- The repo map and repo tree show the backend and the admin dashboard. They also show the `www` docs app and the `packages/medusa` store API routes.
- They show no storefront application and no product card component. The tree list stops at 1000 files, so the dashboard files fill most of it.
- Decision: the compare code goes in a storefront root named `storefront/`. Everything under it is marked **new** below.
- If a storefront already exists in `medusa-appli` outside the visible tree, the LLD must use that root and keep the same sub-paths. Verify in the repo with a search for the product card component.
- If the storefront lives in another repo, the UI stories are blocked. See Risks.
- The UI framework is not stated in `repo-context`. The admin `packages/admin/dashboard` uses React, so this HLD assumes `.tsx` for UI files. Verify the real framework in the storefront root before the LLD.

### New modules (all new)

| Component | Path (new) | Role |
|---|---|---|
| Compare constants | `storefront/src/lib/compare/constants.ts` | `COMPARE_LIMIT = 4` and `COMPARE_STORAGE_KEY = "medusa_compare_products"`. |
| Compare store | `storefront/src/lib/compare/compare-store.ts` | Pure logic. Holds the comparison list. Reads and writes browser storage. Has no UI code. |
| Compare hook or provider | `storefront/src/lib/compare/use-compare.tsx` | Exposes the store to components. Re-renders on change. |
| Compare data loader | `storefront/src/lib/compare/fetch-compare-products.ts` | Loads the listed products from the store API. Maps them to display data. |
| Compare button | `storefront/src/components/compare/compare-button.tsx` | Used on product cards and on the detail page. |
| Comparison page | `storefront/src/pages/compare/index.tsx` | Dedicated page. Shows columns, empty state, remove buttons and Clear All. |

- The product card and the product detail page are existing storefront components. The LLD names them from the real tree. Each only imports `compare-button`.
- The page path `storefront/src/pages/compare/index.tsx` follows the storefront router. The LLD must adjust it to the real routing convention.

### Behaviour by acceptance criterion

- **AC1:** `compare-button` renders in every product card and on the detail page.
- **AC2:** `add` refuses a new product when the list holds `COMPARE_LIMIT` products. It returns `limit_reached`. The button shows a limit message.
- **AC3:** `add` checks for a duplicate before it checks the limit. A product already in the list returns `duplicate` and changes nothing. This holds at 4 products.
- **AC4:** The page renders one column per product in the list. An empty list shows an empty-state message and no columns.
- **AC5:** The page shows image, title, price, variants and availability from the contracts below.
- **AC6:** Each column has a remove button. It calls `remove(id)`. The product can be added again later.
- **AC7:** A Clear All control calls `clear()`.
- **AC8:** The store saves the list to browser storage on every change. It loads the list on start.

## Contracts

No database schema change. No new API route. No new module.

### Compare state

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

- The state stores product ids only. It does not store price or availability. Those change, so the page loads them fresh.
- `add` order: if the id is in `ids`, return `duplicate`. Else if `ids.length >= COMPARE_LIMIT`, return `limit_reached`. Else append the id and return `added`.
- `remove` of an id not in the list does nothing.
- `clear` sets `ids` to an empty list.

### Browser storage

- Storage: `localStorage`. It survives reload and browser restart in the same browser.
- Key: `medusa_compare_products`.
- Value: the JSON text of `CompareState`, for example `{"version":1,"ids":["prod_1","prod_2"]}`.
- The store writes after every `add`, `remove` and `clear` that changes the list. After `clear`, it writes an empty `ids` list. A removed or cleared product does not come back (AC8).
- The store reads the key on the client only. It does not read during server rendering. Components show the empty list until the client reads the key.
- Invalid input resets the list to empty and does not throw. Invalid input means any of these:
  - the stored text is not valid JSON;
  - `version` is not `1`;
  - `ids` is not an array of strings.
- The store removes duplicates from `ids` on load. It cuts the list to the first `COMPARE_LIMIT` ids.
- If `localStorage` is unavailable or throws on write, the store keeps the list in memory for the page session and does not throw.
- The store listens to the browser `storage` event for this key. It reloads the list so open tabs agree.
- Storage is per browser. A different browser or device starts with an empty list.

### Existing store API used

The page uses `GET /store/products`. It is served by `packages/medusa`. The storefront calls it through `@medusajs/js-sdk` (`packages/core/js-sdk`) or the storefront's own client. Verify the call shape in `packages/core/js-sdk`.

Request:

- Filter by the stored ids with the `id` query parameter (a list of ids).
- Send the publishable key header, as the other store routes require.
- Send `region_id` so the API returns `calculated_price`. Use the region the storefront already uses. Verify this in the storefront.
- Ask for these fields: `id`, `title`, `handle`, `thumbnail`, `images.url`, `variants.id`, `variants.title`, `variants.options.value`, `variants.options.option.title`, `variants.calculated_price`, `variants.inventory_quantity`, `variants.manage_inventory`, `variants.allow_backorder`.
- Verify the exact field names against the store product type in `packages/core/types` and the route in `packages/medusa`. The inventory fields come back only when the request carries a publishable key linked to a sales channel.

Display mapping (`CompareProductView`):

| Page field | Source field |
|---|---|
| Image | `thumbnail`. If it is empty, the first `images[].url`. If both are empty, a placeholder image. |
| Title | `title` |
| Price | The lowest `variants[].calculated_price.calculated_amount` with its `currency_code`. Show "from" when variants have different prices. Show a "no price" text when no variant has a price. |
| Variants | `variants[]`. Show each `title`, with its option values. |
| Availability | Derived. See below. |

Availability rule:

- A variant is available when `manage_inventory` is `false`, or `allow_backorder` is `true`, or `inventory_quantity > 0`.
- A product is available when at least one variant is available.
- A product with no variants is unavailable.
- The page shows "Unavailable" for an unavailable product. The product stays on the page.

No variants: when `variants` is empty, the variants area shows a "no variants" message. It is never blank.

### Stored products that no longer exist

- The API does not return a product that was deleted, unpublished or hidden from the sales channel. The product is then missing from the response.
- The page leaves a missing product out. It shows no error for the rest of the list.
- After a successful response, the page calls `remove` for each stored id that is not in the response. The slot is free again, and the storage does not keep dead ids.
- If the request fails (network or server error), the page shows one error message with a retry control. It does not call `remove`. The stored list stays unchanged.
- Order: the page shows products in the order of `ids`, not in the response order.

### UI contracts

- `compare-button` props: `productId: string`. It reads `has(productId)` to show an "added" state. It calls `add`. On `limit_reached` it shows a message that the limit of 4 is reached. On `duplicate` it does nothing visible beyond the "added" state.
- The exact wording of the limit message and the empty-state message is a design choice. It does not change the criteria.
- The page needs the comparison list to hold at most 4 products, so the response has at most 4 products. One request is enough.

## Risks

1. **No storefront in the repo (high).** The repo map and tree show no storefront or product card component. If no storefront exists in `medusa-appli`, the Compare button stories cannot change existing cards. Mitigation: confirm the storefront location before the breakdown. Keep `compare-store.ts` and `fetch-compare-products.ts` free of UI code, so they move to the real storefront without change.
2. **UI framework unknown (medium).** `repo-context` gives no stack. The HLD assumes React and `.tsx`. The LLD must confirm this and adjust file extensions and the router path.
3. **Inventory fields may be absent (medium).** `inventory_quantity` appears only for a publishable key with a sales channel. If it is missing, the availability rule would call every managed-inventory variant unavailable. Mitigation: the LLD must verify the field in a real response and add a test for this case.
4. **Price needs a region (medium).** Without `region_id`, `calculated_price` is empty. The page would show "no price". Mitigation: pass the storefront's current region.
5. **Storage limits (low).** `localStorage` can be full, blocked or disabled in private mode. The store falls back to memory. Persistence (AC8) does not hold in that case. This is acceptable and stated here.
6. **Server rendering mismatch (low).** The server cannot read `localStorage`. Reading only on the client prevents a hydration mismatch. The button may flicker from "not added" to "added" once.
7. **Stale ids (low).** A product can be deleted between visits. The cleanup rule in Contracts handles it.

## ADRs

### ADR-1: Keep the compare list in `localStorage`, ids only

- Decision: store `{ version: 1, ids }` under `medusa_compare_products` in `localStorage`.
- Why: AC8 asks for browser storage that survives return visits on the same browser. `sessionStorage` does not. A cookie adds weight to every request. A server-side list needs a login and is out of scope.
- Consequence: price and availability are always loaded fresh. The list does not follow the customer to another browser.

### ADR-2: No backend change

- Decision: use the existing `GET /store/products` route. Add no module, route or table.
- Why: the page needs only product data that the store API already returns. All state is per browser.
- Consequence: no migration, no OAS change, no change to `packages/medusa`.

### ADR-3: Check duplicate before limit

- Decision: `add` returns `duplicate` before it checks `COMPARE_LIMIT`.
- Why: AC3 and its clarification say a repeated product is never treated as a fifth product, even at 4.

### ADR-4: Derive availability in the storefront

- Decision: compute availability from `manage_inventory`, `allow_backorder` and `inventory_quantity`.
- Why: the store API gives no single "available" field on a product. Use the variant fields it gives.
- Consequence: the rule lives in `fetch-compare-products.ts` with unit tests. Change it there only.

### ADR-5: Separate logic from UI

- Decision: put the store and the loader in `storefront/src/lib/compare/`, with no UI imports.
- Why: the storefront location and UI framework are not confirmed (Risks 1 and 2). Pure logic moves easily and tests without a browser UI.

### ADR-6: Drop missing products silently, only after a good response

- Decision: remove stored ids missing from a successful response. Keep the list when the request fails.
- Why: AC5 says a deleted product leaves the page with no error. A failed request must not erase the customer's list.
