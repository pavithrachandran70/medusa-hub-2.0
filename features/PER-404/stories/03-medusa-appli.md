# Story 03-medusa-appli: A comparison page that shows selected products side by side with remove and Clear All

**Repo:** `medusa-appli`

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
