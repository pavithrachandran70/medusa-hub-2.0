# Breakdown: Product Comparison (PER-404)

All three stories are in one repo, `medusa-appli`, and are built in this order:

1. Story 1: comparison state and persistence (new package, core layer)
2. Story 2: Compare button and `useCompare` hook
3. Story 3: comparison page with remove and Clear All

The ticket's AC1–AC8 are unchanged. The stories below adapt them without adding new epic ACs. Where a story's AC is a clarification of an existing AC, it says so.

### Story 1: A comparison store that holds up to 4 products and persists them in browser storage

**Repo:** `medusa-appli`

#### Context
No storefront package exists in the repo, so this story creates the new private workspace package `packages/storefront/compare` and its framework-agnostic core. The core holds the selection (add, remove, clear, limit, duplicate rules) and mirrors it to `localStorage`. Stories 2 and 3 build their UI on it.

#### Scope
- `package.json` (root): add `"packages/storefront/*"` to `workspaces.packages` (existing file, this story owns this change)
- `packages/storefront/compare/package.json` (new)
- `packages/storefront/compare/tsconfig.json` (new)
- `packages/storefront/compare/vitest.config.ts` (new; jsdom environment, mirrored from `packages/admin/dashboard`, verify there)
- `packages/storefront/compare/src/index.ts` (new; this story owns the core exports)
- `packages/storefront/compare/src/core/constants.ts` (new)
- `packages/storefront/compare/src/core/types.ts` (new)
- `packages/storefront/compare/src/core/storage.ts` (new)
- `packages/storefront/compare/src/core/compare-store.ts` (new)
- `packages/storefront/compare/src/core/storage.spec.ts` (new)
- `packages/storefront/compare/src/core/compare-store.spec.ts` (new)

#### Implementation Pointers
- Root `package.json`: in `workspaces.packages`, add the glob `packages/storefront/*`. The existing globs are one level deep and do not match `packages/storefront/compare`.
- `packages/storefront/compare/package.json`: private package. It depends on `@medusajs/js-sdk` and `@medusajs/types`. `react` is a peer dependency. Copy the `scripts` shape (build, test) from a sibling package (`packages/admin/admin-shared` for build, `packages/admin/dashboard` for vitest). Verify the module format and import-extension rules under `Node16` there.
- `tsconfig.json`: extend `../../../_tsconfig.base.json` and set `"lib": ["ES2021", "DOM"]` and `"jsx": "react-jsx"`. The base config sets neither.
- `core/constants.ts`: export `COMPARE_STORAGE_KEY = "medusa:compare"`, `MAX_COMPARE_ITEMS = 4` and `COMPARE_SCHEMA_VERSION = 1`.
- `core/types.ts`: export `CompareItem { productId: string; addedAt: number }`, `StoredCompare { version: number; items: CompareItem[] }` and `AddResult = "added" | "duplicate" | "limit_reached"`.
- `core/storage.ts`: export `readStored()`, which returns validated `CompareItem[]`, and `writeStored(items)`. These are the only functions that touch `window.localStorage`.
  - `readStored` applies these rules in order:
    - A missing key, unparsable JSON, a non-object value, or `items` that is not an array gives an empty list and does not throw.
    - `version !== 1` gives an empty list.
    - Entries without a non-empty string `productId` are dropped.
    - Duplicate `productId`s are dropped, keeping the first.
    - The list is truncated to the first 4 entries.
  - `writeStored` writes the full `{ version, items }` object synchronously. If storage is missing or throws, it swallows the error and the store keeps working in memory.
- `core/compare-store.ts`: export `createCompareStore()` (or a `CompareStore` class, same contract) with these members:
  - `getItems()` returns the current `items`.
  - `add(productId): AddResult`. It checks for a duplicate first and returns `"duplicate"`, even when the comparison is full. Then, if there are already 4 items, it returns `"limit_reached"`. Otherwise it appends `{ productId, addedAt: Date.now() }` and returns `"added"`. State is unchanged for the last two results.
  - `remove(productId)` removes the entry if present, and otherwise does nothing.
  - `clear()` empties the list.
  - `has(productId)`.
  - `subscribe(listener)`, returning an unsubscribe function. It is compatible with `useSyncExternalStore`. It also listens to the `window` `storage` event for `COMPARE_STORAGE_KEY`, re-reads via `readStored`, and notifies.
  - Every successful `add`, `remove` and `clear` calls `writeStored` and then notifies subscribers.
  - Export a shared default instance for the React bindings (stories 2 and 3) to use.
- `src/index.ts`: export the constants, the types and the store from `core`. Story 2 adds the Compare button exports, and story 3 adds the page exports.

#### Acceptance Criteria
1. Given the comparison holds fewer than 4 products, when a product that is not selected is added, then it is added and keeps its insertion order. (AC2)
2. Given the comparison already holds 4 products, when a fifth product is added, then it is not added and the original 4 remain, and the result reports that the limit was reached. (AC2)
3. Given a product is already in the comparison, when it is added again, then the comparison does not change and the product appears only once, including when the comparison holds 4 products. A duplicate attempt does not count toward the limit. (AC3)
4. Given a product is removed, when the comparison is read, then the removed product is gone, the other products remain, and the removed product can be added again. Removing a product from a full comparison frees a slot. (AC6 behaviour at store level)
5. Given the comparison holds one or more products, when it is cleared, then no products remain. (AC7 behaviour at store level)
6. Given the customer has products in the comparison, when the customer reloads or returns on the same browser, then the same selection is restored. Given products were removed or the comparison was cleared, when the customer returns, then the removed products do not come back. (AC8)
7. Given the stored value is missing, unreadable or in an unknown format, when the comparison loads, then it starts empty without an error. Given it contains invalid entries, duplicates or more than 4 entries, then only valid, unique entries up to the first 4 are kept. (AC8 clarification)
8. Given browser storage is unavailable or fails, when products are added, removed or cleared, then the comparison keeps working for the current page session without showing an error. (AC8 clarification)

#### Dependencies
`None`

#### Out of Scope
- The Compare button and `useCompare` hook (Story 2).
- The comparison page, the user-facing remove and Clear All controls, and fetching product data (Story 3).
- Any change to `packages/medusa`, the admin dashboard or `www`.

#### Verification Approach
10 tests, using vitest with jsdom in the new package:
1. `compare-store.spec.ts`: adding up to 4 new products returns `added` and keeps insertion order.
2. `compare-store.spec.ts`: adding a fifth product returns `limit_reached` and leaves the 4 items unchanged.
3. `compare-store.spec.ts`: adding a duplicate returns `duplicate` and leaves state unchanged, including when the store holds 4 items.
4. `compare-store.spec.ts`: `remove` keeps the other items, frees a slot in a full store, and allows re-adding the removed product.
5. `compare-store.spec.ts`: `clear` empties the store.
6. `compare-store.spec.ts`: a new store instance created after `add`, `remove` and `clear` restores the same selection from `localStorage`.
7. `storage.spec.ts`: a missing key, invalid JSON and an unknown `version` all give an empty list without throwing.
8. `storage.spec.ts`: entries without a valid `productId` are dropped, duplicates are removed keeping the first, and a list of more than 4 is truncated to the first 4.
9. `storage.spec.ts`: when `localStorage` throws, `add` still works in memory and no error is raised.
10. `compare-store.spec.ts`: a `storage` event for `medusa:compare` from another tab refreshes the items and notifies subscribers.

### Story 2: A Compare button for product cards and detail pages, backed by a `useCompare` hook

**Repo:** `medusa-appli`

#### Context
This story adds the React layer over the Story 1 store and the Compare control. One component serves both product cards and product detail pages, and shows the selected state and the limit message. Hosts mount it. No storefront exists in this repo, so mounting it inside actual card and detail pages is the host's job (see the epic open questions).

#### Scope
- `packages/storefront/compare/src/react/use-compare.ts` (new)
- `packages/storefront/compare/src/react/compare-button.tsx` (new)
- `packages/storefront/compare/src/react/compare-button.spec.tsx` (new)
- `packages/storefront/compare/src/index.ts` (Story 1 creates it; this story only adds the `useCompare` and `CompareButton` exports)

#### Implementation Pointers
- `react/use-compare.ts`: export `useCompare()`. It uses `useSyncExternalStore` over the shared store instance from `core/compare-store.ts` and returns `{ items, add, remove, clear, has }`. `add` returns the `AddResult`. Story 3 reuses this hook.
- `react/compare-button.tsx`: export `CompareButton` with the prop `productId: string`. It uses `useCompare`.
  - When the product is not selected, it renders a button labelled "Compare". Clicking it calls `add(productId)`.
  - When the product is selected, it renders a selected state labelled "In comparison" with `aria-pressed="true"`. Clicking does not change the selection (there is no toggle-off).
  - When `add` returns `"limit_reached"`, it shows a visible, non-blocking message that the 4-product limit has been reached. The wording is an implementation detail. The refusal is never silent.
  - When `add` returns `"duplicate"`, it shows no change and no error.
- `src/index.ts`: add the exports `useCompare` and `CompareButton` (Story 1 owns the core exports in the same file).

#### Acceptance Criteria
1. Given a product card or a product detail page in a storefront, when it shows the `CompareButton` for that product, then the card or page displays a Compare button. The same component serves both. (AC1)
2. Given the comparison holds fewer than 4 products, when the customer clicks Compare on a product that is not selected, then it is added and the button shows that it is in the comparison. (AC2)
3. Given the comparison already holds 4 products, when the customer clicks Compare on a fifth product, then it is not added, the original 4 remain, and the customer is told the limit has been reached. (AC2)
4. Given a product is already in the comparison, when the customer clicks Compare on it again, from a card or a detail page, then the comparison does not change and the product appears only once. (AC3)
5. Given the comparison was restored from browser storage, when the Compare button for a selected product is displayed, then it shows the selected state. (AC8)

#### Dependencies
- Story 1 — provides the store, its add result values and persistence that the hook and button use.

#### Out of Scope
- The store, persistence and storage schema (Story 1).
- The comparison page, remove and Clear All controls, and product data fetching (Story 3).
- Mounting `CompareButton` into a real storefront's cards and pages, which lives outside this repo until the storefront location is confirmed.

#### Verification Approach
5 tests, using vitest with `@testing-library/react` and `@testing-library/user-event` in `compare-button.spec.tsx`:
1. An unselected product renders "Compare", and clicking it adds the product and switches the button to "In comparison" with `aria-pressed="true"`.
2. Clicking the button on an already selected product leaves the selection unchanged, with no duplicate.
3. With 4 products selected, clicking Compare on a fifth shows the limit message, and the selection still holds the original 4.
4. Two `CompareButton` instances (card and detail page usage) for different products share one store, so adding via one updates the selection seen by the other.
5. With a selection pre-seeded in `localStorage` under `medusa:compare`, a freshly mounted `CompareButton` for a selected product shows the selected state.

### Story 3: A comparison page that shows selected products side by side with remove and Clear All

**Repo:** `medusa-appli`

#### Context
This story adds the dedicated comparison page the customer opens to compare the selected products. It fetches fresh product data from the existing Store API, shows each product's image, title, price, variants and availability, and lets the customer remove products individually or clear all. The host mounts it on a route.

#### Scope
- `packages/storefront/compare/src/core/fetch-compare-products.ts` (new)
- `packages/storefront/compare/src/core/fetch-compare-products.spec.ts` (new)
- `packages/storefront/compare/src/react/compare-page.tsx` (new)
- `packages/storefront/compare/src/react/compare-page.spec.tsx` (new)
- `packages/storefront/compare/src/index.ts` (Story 1 creates it; this story only adds the `ComparePage` and `fetchCompareProducts` exports)
- Read only, for verification: `packages/medusa/src/api/store/products` (route, query config, validators). This story changes nothing there unless the fallback below applies.

#### Implementation Pointers
- `core/fetch-compare-products.ts`: export `fetchCompareProducts(sdk, ids, regionId)` returning `{ products: HttpTypes.StoreProduct[]; missingIds: string[] }`.
  - It calls `sdk.store.product.list` with `id` set to the selected IDs (at most 4), `region_id` set to `regionId`, `limit: 4`, and `fields` covering `id`, `title`, `handle`, `thumbnail`, options and option values, and variants with their options, `calculated_price`, `manage_inventory`, `allow_backorder` and `inventory_quantity`.
  - It re-orders `products` to match `ids`. Any requested ID that was not returned goes into `missingIds`.
  - Type `sdk` with the js-sdk client class (verify the exported name in `packages/core/js-sdk`), and the result with `HttpTypes` from `@medusajs/types`. The host supplies both the SDK and `regionId`.
- `react/compare-page.tsx`: export `ComparePage` with the props `sdk` and `regionId`. It uses `useCompare` (Story 2).
  - **Empty:** when `items` is empty, it shows an empty state saying no products are selected, with no product columns and no fetch.
  - **Loading and error:** with 1 to 4 items, it calls `fetchCompareProducts` and shows a loading state. On a request failure it shows an error with a retry control and leaves the stored selection unchanged.
  - **Columns:** one column per item in `items` order, with the product image, title, price, variants and availability.
    - Image: `thumbnail`, or a placeholder when missing.
    - Price: the lowest `calculated_price` across variants, with currency. It shows a dash if no variant has one, or if `regionId` is missing.
    - Variants: every variant with its title and option values.
    - Availability: "In stock" or "Out of stock" only. A variant is available if `manage_inventory` is false, or `allow_backorder` is true, or `inventory_quantity > 0`. A product is "In stock" if any variant is available.
    - A missing value in one column does not affect the others.
  - **Unavailable products:** every ID in `missingIds` is shown as an "unavailable" column with no product data and a remove control. It counts toward the 4-product limit until removed or cleared. It is never dropped automatically.
  - **Remove:** each column has a remove control that calls `remove(productId)`.
  - **Clear All:** it is shown when at least one item is selected and calls `clear()`.
- Before building the page, verify in `packages/medusa/src/api/store/products` that the `id` array filter is accepted, the listed `fields` (including variant options) are allowed, `inventory_quantity` is returned for store requests (it usually needs a publishable key with a sales channel and an explicit `+variants.inventory_quantity` field), and `calculated_price` is returned when `region_id` is passed. If any check fails, stop and raise a separate story to change the store products allowed-fields config. A new route is not planned.
- `src/index.ts`: add the exports `ComparePage` and `fetchCompareProducts`.

#### Acceptance Criteria
1. Given the customer has selected one or more products, when the customer opens the comparison page, then the selected products are displayed side by side. (AC4)
2. Given the comparison is empty, when the customer opens the comparison page, then it shows an empty state saying no products are selected and no product columns. (AC4)
3. Given the page shows selected products, then each product shows its image, title, price, variants and availability. (AC5)
4. Given a product has no value for one field, such as no image, when the page is displayed, then the other fields are still shown and the layout stays aligned for the other products. (AC5 clarification)
5. Given the page shows selected products, when the customer removes one product, then it disappears, the remaining products stay selected, and the removed product can be added again. Removing a product from a full comparison of 4 frees a slot. (AC6)
6. Given the comparison holds one or more products, when the customer uses Clear All, then all products are removed and the page shows the empty state. (AC7)
7. Given a persisted product can no longer be shown, when the customer opens the comparison page, then the page does not break, the remaining products are still shown, and the customer can still remove or clear the unavailable entry. (AC8 clarification)
8. Given the customer returns to the comparison page on the same browser, when the page loads, then it shows the persisted selection, and it does not bring back products removed or cleared earlier. (AC8)

#### Dependencies
- Story 1 — provides the store, its remove and clear operations, and persistence that the page reads and changes.
- Story 2 — provides `useCompare`, which the page uses, and the Compare button that fills the comparison.

#### Out of Scope
- The store and persistence rules (Story 1).
- The Compare button and `useCompare` (Story 2).
- Choosing the route path, creating the SDK, and choosing the region, which belong to the host storefront.
- Any change to the Store API. A needed change is a separate story (see Risks).

#### Verification Approach
10 tests, using vitest with `@testing-library/react` and `@testing-library/user-event`:
1. `fetch-compare-products.spec.ts`: with a mocked SDK, it calls `store.product.list` with `id`, `region_id`, `limit: 4` and the required `fields`, and returns `products` in the order of the requested IDs.
2. `fetch-compare-products.spec.ts`: a requested ID the API does not return is reported in `missingIds`.
3. `compare-page.spec.tsx`: with an empty selection, it shows the empty state, no columns, and makes no fetch call.
4. `compare-page.spec.tsx`: with 2 selected products, it shows two columns in selection order, each with image, title, lowest price, variants with option values, and availability.
5. `compare-page.spec.tsx`: a product with no thumbnail shows a placeholder, one with no price or a missing `regionId` shows a dash, and the other columns are unaffected.
6. `compare-page.spec.tsx`: availability shows "In stock" when `manage_inventory` is false, when `allow_backorder` is true, or when `inventory_quantity > 0`, and "Out of stock" otherwise.
7. `compare-page.spec.tsx`: an ID in `missingIds` shows an unavailable column with a remove control, and the other columns render normally.
8. `compare-page.spec.tsx`: removing one product keeps the others selected, removes it from storage, and leaves it re-addable.
9. `compare-page.spec.tsx`: Clear All removes all products, shows the empty state, and leaves storage empty.
10. `compare-page.spec.tsx`: a failed fetch shows an error with a retry control and leaves the stored selection unchanged.

## Cross-story ownership

- `packages/storefront/compare/src/index.ts` is created by Story 1 with the `core` exports. Story 2 adds only the `useCompare` and `CompareButton` exports. Story 3 adds only the `ComparePage` and `fetchCompareProducts` exports.
- `useCompare` (`react/use-compare.ts`) is owned by Story 2. Story 3 only consumes it.
- Remove and Clear All behaviour at store level (`remove`, `clear` in `core/compare-store.ts`) is owned by Story 1. The user-facing controls on the page are owned by Story 3.
- The root `package.json` workspace change is owned by Story 1. No other story edits it.

## Dependencies between stories

- Story 1 has no dependencies.
- Story 2 depends on Story 1.
- Story 3 depends on Stories 1 and 2.

## Risks

- **The storefront location is unconfirmed.** The new package location is provisional. The core and React split limits the rework to the React layer if the storefront lives elsewhere.
- **The Store API assumptions may not hold** (`id` filter, `inventory_quantity`, `calculated_price`). Story 3 verifies them before building. If one fails, a separate story changes the store products allowed-fields config. No new route is planned.
- **The build and test setup is not confirmed.** `repo-context` has no test or lint command, and the base tsconfig lacks `DOM` and `jsx`. Story 1 mirrors a sibling package and records the exact commands in its LLD.
- **`localStorage` may be blocked or full.** The store falls back to memory, so AC8 cannot be met in that case. This is documented behaviour, not an error.
- **Unavailable products occupy slots** of the 4-product limit until removed or cleared. This is a deliberate choice.

## Open questions

1. **Where does the storefront live?** (requirements open question 1) This is pending the TPM gate. Mounting `CompareButton` into real cards and pages, and `ComparePage` on a route, happens in whichever storefront the host provides.
2. **Product sign-off on the HLD decisions** for requirements open questions 2–5: unavailable products are shown and count toward the limit, all variants are listed with option values, availability is in stock or out of stock only, and a selected product shows an "In comparison" state with no toggle-off.
