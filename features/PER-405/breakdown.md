# Breakdown: PER-405 Product Comparison in the storefront

## Overview

- Repo: `medusa-appli` (the only project repo). Base branch `develop`.
- Backend change: none. The feature adds browser state and one new page, and reads the existing `GET /store/products` route.
- Storefront root: the repo tree shows no storefront application, so new files go under `storefront/` (marked new). If a storefront already exists in `medusa-appli`, the LLD keeps the same sub-paths under its real root. If none exists, Story 3 and Story 4 are blocked (see Risks).
- Stories 1 and 2 contain no UI code. Stories 3 and 4 consume them.

## Execution order

1. Story 1: Compare list persists in the browser and can be shared with components
2. Story 2: Compare product data loads from the store API with display fields and availability
3. Story 3: Compare button on product cards and the product detail page
4. Story 4: Comparison page with remove and Clear All

---

### Story 1: Compare list persists in the browser and can be shared with components

**Repo:** `medusa-appli`

#### Context
Everything else in this feature reads or changes the list of products selected for comparison. This story builds that list as UI-free logic with its limit, duplicate rule and browser storage. It also adds a small hook that components use.

#### Scope
- `storefront/src/lib/compare/constants.ts` (new)
- `storefront/src/lib/compare/compare-store.ts` (new)
- `storefront/src/lib/compare/use-compare.tsx` (new)
- `storefront/src/lib/compare/__tests__/compare-store.spec.ts` (new)

#### Implementation Pointers
- `constants.ts`: export `COMPARE_LIMIT = 4` and `COMPARE_STORAGE_KEY = "medusa_compare_products"`.
- `compare-store.ts`: export the types `CompareState` (`{ version: 1, ids: string[] }`) and `AddResult` (`"added" | "duplicate" | "limit_reached"`). Export the `CompareStore` interface with `getIds`, `has`, `add`, `remove`, `clear` and `subscribe`. Export a factory (for example `createCompareStore`) and a shared instance for the app.
- `add(productId)` order: if the id is already in `ids`, return `duplicate`. Otherwise, if `ids.length >= COMPARE_LIMIT`, return `limit_reached`. Otherwise append the id and return `added`.
- `remove` of an absent id changes nothing. `clear` sets `ids` to an empty list.
- Every `add`, `remove` and `clear` that changes the list writes the JSON of `CompareState` to `localStorage` under `COMPARE_STORAGE_KEY`. `clear` writes an empty `ids` list. Each change notifies subscribers.
- Load from `localStorage` on the client only, never during server rendering. Before the client read, the list is empty.
- On load: invalid JSON, a `version` other than `1`, or `ids` that is not an array of strings resets the list to empty without throwing. Otherwise remove duplicate ids, then keep the first `COMPARE_LIMIT`.
- If `localStorage` is unavailable or a write throws, keep the list in memory and do not throw.
- Listen to the browser `storage` event for `COMPARE_STORAGE_KEY`. On a change, reload the list and notify subscribers.
- `use-compare.tsx`: a hook or provider that exposes the store (`ids`, `has`, `add`, `remove`, `clear`) and re-renders on `subscribe` notifications. It is not tested separately; Stories 3 and 4 exercise it. Verify the UI framework in the storefront root before writing it.

#### Acceptance Criteria
1. Given the comparison list holds fewer than 4 products, when a product not yet in the list is added, then it is added and the list grows by one. (AC2)
2. Given the comparison list holds exactly 4 products, when a fifth, different product is added, then it is not added, the list still holds the original 4 products, and the result reports that the limit was reached. (AC2)
3. Given a product is already in the list, when it is added again, then the list is unchanged and the product appears only once. (AC3)
4. Given the list holds 4 products, when one of them is added again, then the list is unchanged and the product is not treated as a fifth product. (AC3)
5. Given a product is removed, then it leaves the list and the other products remain. Given the list is cleared, then it becomes empty. (AC6, AC7)
6. Given a product was removed, when it is added again, then it can be added, subject to the limit of 4. (AC6)
7. Given the list holds products, when the page is reloaded or the storefront is reopened in the same browser, then the list contains the same products in the same order. (AC8)
8. Given a product was removed or the list was cleared, when the customer returns later in the same browser, then the list reflects that and does not bring the products back. (AC8)
9. Given a different browser or device with empty storage, then the list starts empty. (AC8)

#### Dependencies
None

#### Out of Scope
- Showing the limit-reached message and the Compare button: Story 3.
- Loading product data and the comparison page: Stories 2 and 4.

#### Verification Approach
14 unit tests in `storefront/src/lib/compare/__tests__/compare-store.spec.ts`:
1. `add` of a new id returns `added`, appends it, and writes the key `medusa_compare_products`.
2. Adding a fifth, different id returns `limit_reached` and the list stays at 4.
3. `add` of an id already present (fewer than 4 in the list) returns `duplicate` and changes nothing.
4. `add` of an id already present with 4 in the list returns `duplicate`, not `limit_reached`.
5. `remove` deletes only that id and persists; `remove` of an absent id changes nothing.
6. `clear` empties the list and writes an empty `ids` list.
7. A new store on the same storage loads the same ids in the same order.
8. A new store after `remove` or `clear` does not bring the products back.
9. A new store on empty storage starts with an empty list.
10. Invalid stored data resets to empty without throwing: bad JSON, `version` other than 1, `ids` not an array of strings.
11. On load, duplicates are removed and the list is cut to the first 4.
12. If `localStorage` throws on write, the list stays in memory and nothing throws.
13. A `storage` event for the key reloads the list and notifies subscribers.
14. A `subscribe` listener is called on a change, and not after unsubscribing.

---

### Story 2: Compare product data loads from the store API with display fields and availability

**Repo:** `medusa-appli`

#### Context
The comparison page stores only product ids, so it needs a loader that turns ids into the product data to display. This story builds that loader and the rule for availability, so Story 4 can render it.

#### Scope
- `storefront/src/lib/compare/fetch-compare-products.ts` (new)
- `storefront/src/lib/compare/__tests__/fetch-compare-products.spec.ts` (new)

#### Implementation Pointers
- `fetch-compare-products.ts`: export `fetchCompareProducts(ids, options)`, where `options` carries the region id. It resolves to `{ products: CompareProductView[], missingIds: string[] }`. Export the `CompareProductView` type with image, title, price, variants and availability.
- Call `GET /store/products` (served by `packages/medusa`) through `@medusajs/js-sdk` (`packages/core/js-sdk`) or the storefront's own client. Verify the call shape in `packages/core/js-sdk`. Filter with the `id` parameter, send the publishable key header and `region_id`, and request: `id`, `title`, `handle`, `thumbnail`, `images.url`, `variants.id`, `variants.title`, `variants.options.value`, `variants.options.option.title`, `variants.calculated_price`, `variants.inventory_quantity`, `variants.manage_inventory`, `variants.allow_backorder`. Verify the names against the store product type in `packages/core/types` and `integration-tests/http/__tests__/product/store/product.spec.ts`.
- Image: `thumbnail`, else the first `images[].url`, else a placeholder.
- Price: the lowest `variants[].calculated_price.calculated_amount` with its `currency_code`. Flag "from" when variant prices differ. Report "no price" when no variant has a price.
- Variants: each `title` with its option values. An empty `variants` list is returned as empty, so the page can show a "no variants" message.
- Availability: a variant is available when `manage_inventory` is `false`, or `allow_backorder` is `true`, or `inventory_quantity > 0`. A product is available when at least one variant is available. A product with no variants is unavailable.
- Output order follows `ids`, not the response order. `missingIds` lists every requested id absent from a successful response.
- An empty `ids` list makes no request and resolves to empty results.
- A failed request rejects. The loader never swallows the error and never decides to remove ids; the page (Story 4) does that.

#### Acceptance Criteria
1. Given the comparison page shows a product, then its image, title, price, variants and availability are available to display. (AC5)
2. Given a product is unavailable, then it is still returned and its availability is unavailable. (AC5)
3. Given a product has no variants, then it is still returned with an empty variants list, and its availability is unavailable. (AC5)
4. Given a stored product no longer exists in the store, then it is left out of the products and reported as missing, with no error for the rest of the list. (AC5)

#### Dependencies
None. This story reads the existing store API and does not use Story 1.

#### Out of Scope
- Rendering, empty state, error message and retry control: Story 4.
- Removing missing ids from storage: Story 4, using `remove` from Story 1.

#### Verification Approach
13 unit tests in `storefront/src/lib/compare/__tests__/fetch-compare-products.spec.ts`, with the API client mocked:
1. The request goes to `GET /store/products` with the `id` filter, `region_id`, the publishable key header and the listed fields.
2. Image uses `thumbnail`, else the first `images[].url`, else the placeholder (three cases in one test).
3. Price is the lowest `calculated_amount` with its `currency_code`, flagged "from" when prices differ, and "no price" when none exist.
4. Variants map to a title with option values.
5. A variant with `manage_inventory: false` makes the product available.
6. A variant with `allow_backorder: true` makes the product available.
7. `inventory_quantity > 0` makes the product available; all variants at 0 make it unavailable.
8. A product with no variants is unavailable and has an empty variants list.
9. `manage_inventory: true` with `inventory_quantity` missing counts as unavailable.
10. Output order follows `ids`, not the response order.
11. Ids absent from the response are returned in `missingIds`, with no error.
12. A failed request rejects with the error.
13. An empty `ids` list makes no request.

---

### Story 3: Compare button on product cards and the product detail page

**Repo:** `medusa-appli`

#### Context
This story lets customers add a product to the comparison list from a product card and from a product detail page. It uses the list from Story 1 and shows the limit message when the list is full.

#### Scope
- `storefront/src/components/compare/compare-button.tsx` (new)
- `storefront/src/components/compare/__tests__/compare-button.spec.tsx` (new)
- The existing product card component: path not in the visible repo tree. Find it with a search and name it in the LLD. One import and one element only.
- The existing product detail page: path not in the visible repo tree. Find it with a search and name it in the LLD. One import and one element only.
- Tests that the card and the detail page render the button: add to the existing test files for those components, or new files beside them. The LLD names the paths.

#### Implementation Pointers
- `compare-button.tsx`: a component with prop `productId: string`. It reads `has(productId)` from `use-compare` (Story 1) to show an "added" state. On click it calls `add(productId)`.
  - On `limit_reached`, it shows a message that the limit of 4 has been reached.
  - On `duplicate`, it shows no message and stays in the "added" state.
  - Exact wording of the message is a design choice.
- Product card component: render `<CompareButton productId={...} />`, and change nothing else.
- Product detail page: render `<CompareButton productId={...} />`, and change nothing else.
- This story owns all changes to the card and the detail page. Story 1 owns the add logic, and this story calls it without changing it.

#### Acceptance Criteria
1. Given a customer is viewing any list of product cards, when the cards render, then every product card shows a Compare button. (AC1)
2. Given a customer is viewing a product detail page, when the page renders, then it shows a Compare button for that product. (AC1)
3. Given the list holds fewer than 4 products, when the customer clicks Compare on a product not in the list, then the product is added. (AC2)
4. Given the list holds 4 products, when the customer clicks Compare on a fifth, different product, then it is not added and the customer sees a message that the limit of 4 has been reached. (AC2)
5. Given a product is already in the list, when the customer clicks Compare on it again, then the list is unchanged and the product appears only once. (AC3)
6. Given the list holds 4 products, when the customer clicks Compare on one of them, then the list is unchanged and no limit message is shown. (AC3)

#### Dependencies
- Story 1 — provides `add`, `has` and the `use-compare` hook that the button uses.

#### Out of Scope
- The comparison page and its remove and Clear All controls: Story 4.
- Changing the add, limit or duplicate logic: Story 1.

#### Verification Approach
7 tests:
1. `compare-button.spec.tsx`: shows the Compare label and the not-added state when the id is not in the list.
2. `compare-button.spec.tsx`: a click adds the product to the list and shows the "added" state.
3. `compare-button.spec.tsx`: with 4 other products in the list, a click leaves the list unchanged and shows the limit message.
4. `compare-button.spec.tsx`: a click on a product already in the list leaves the list unchanged and shows no message.
5. `compare-button.spec.tsx`: a click on a product already in a list of 4 leaves the list unchanged and shows no limit message.
6. Product card test: the card renders a Compare button for its product.
7. Product detail page test: the page renders a Compare button for its product.

---

### Story 4: Comparison page with remove and Clear All

**Repo:** `medusa-appli`

#### Context
This story adds the dedicated page that shows the selected products side by side. It uses the list from Story 1 and the product data from Story 2, and gives customers the controls to remove one product or clear all.

#### Scope
- `storefront/src/pages/compare/index.tsx` (new). Adjust the path to the real storefront routing convention.
- `storefront/src/__tests__/compare-page.spec.tsx` (new). It sits outside `pages/` so that a router does not treat it as a route. Adjust to the storefront's test layout.

#### Implementation Pointers
- `index.tsx`: the comparison page. It reads the ids from `use-compare` (Story 1) and calls `fetchCompareProducts` (Story 2) with the ids and the storefront's current region.
- One column per product, in the order of the stored ids: image, title, price, variants and availability.
  - A product with an empty variants list shows a "no variants" message instead of a blank area.
  - An unavailable product stays on the page and shows "Unavailable".
- Empty list: show an empty-state message and no product columns. Exact wording is a design choice.
- Each column has a remove control that calls `remove(id)` from Story 1. A Clear All control calls `clear()`.
- After a successful response, call `remove` for each id in `missingIds`, and show no error for the rest of the list.
- If the request fails, show one error message with a retry control and do not call `remove`.
- Read the ids on the client only. Until the client has read storage, the page shows the empty state. Verify this does not cause a hydration mismatch.

#### Acceptance Criteria
1. Given the comparison list holds one or more products, when the customer opens the comparison page, then every product in the list appears side by side on that page. (AC4)
2. Given the comparison list is empty, when the customer opens the comparison page, then the page shows an empty-state message and no product columns. (AC4)
3. Given the page shows a product, then it shows that product's image, title, price, variants and availability. (AC5)
4. Given a product is unavailable, then it still appears and its availability is shown as unavailable. (AC5)
5. Given a product has no variants, then it still appears and its variants area shows a "no variants" message. (AC5)
6. Given a product in the stored list no longer exists in the store, when the page loads, then the product is left out and no error is shown for the rest of the list. (AC5)
7. Given the page shows two or more products, when the customer removes one, then it disappears from the page and from the list, and the other products remain. (AC6)
8. Given a product was removed, when the customer clicks Compare on it again, then it can be added again, subject to the limit of 4. (AC6)
9. Given the list holds one or more products, when the customer chooses Clear All, then the list becomes empty and the page shows its empty state. (AC7)
10. Given the customer has products in the list, when the customer reloads the page or reopens the storefront in the same browser, then the page shows the same products. (AC8)

#### Dependencies
- Story 1 — provides the list, `remove`, `clear` and the `use-compare` hook.
- Story 2 — provides `fetchCompareProducts` and the display data and availability.

#### Out of Scope
- The Compare button on cards and the detail page: Story 3.
- The store logic, storage and loader logic: Stories 1 and 2. This story only calls them.

#### Verification Approach
11 tests in `storefront/src/__tests__/compare-page.spec.tsx`, with the loader mocked and a real store on a fake `localStorage`:
1. An empty list shows the empty state and no columns.
2. The page shows one column per stored id, in the order of the ids.
3. Each column shows image, title, price, variants and availability.
4. An unavailable product still appears and shows "Unavailable".
5. A product with no variants shows the "no variants" message.
6. Ids in `missingIds` are left out with no error, and `remove` is called for each of them.
7. Removing one product removes it from the page and from storage, and the others remain.
8. After a removal, adding the product again succeeds, and a fifth different product is still refused at 4.
9. Clear All empties the list and storage, and the page shows the empty state.
10. A failed request shows one error message with a retry control, and the stored list is unchanged.
11. Mounting the page again with the same storage shows the same products.

---

## Cross-story dependencies

- Story 1 → Story 3, Story 4 (the list and hook).
- Story 2 → Story 4 (the loader).
- Stories 1 and 2 are independent of each other.
- Change ownership:
  - Story 1 owns `constants.ts`, `compare-store.ts` and `use-compare.tsx`.
  - Story 2 owns `fetch-compare-products.ts`.
  - Story 3 owns `compare-button.tsx` and the one-element changes to the product card and the detail page.
  - Story 4 owns `pages/compare/index.tsx`.
  - No file or function is changed by two stories.

## Risks

1. **No storefront in the repo (high).** The repo tree shows no storefront or product card component. If none exists in `medusa-appli`, Story 3 and Story 4 are blocked. Stories 1 and 2 have no UI code and move unchanged to the real storefront. Confirm the storefront location before starting Story 3.
2. **UI framework unknown (medium).** `repo-context` gives no stack. React and `.tsx` are assumed from `packages/admin/dashboard`. Confirm before writing Story 1's hook.
3. **Inventory fields may be absent (medium).** `inventory_quantity` is returned only for a publishable key linked to a sales channel. Without it, managed-inventory variants show as unavailable. Story 2 verifies the field against a real response.
4. **Price needs a region (medium).** Without `region_id`, `calculated_price` is empty and the page shows "no price". Story 4 passes the storefront's current region.
5. **Test and lint commands unknown (medium).** Both are empty in `repo-context`. Read them from the root `package.json` and do not guess.
6. **Storage unavailable (low).** If `localStorage` is blocked or full, the list is kept in memory and persistence (AC8) does not hold in that case.
7. **Server rendering mismatch (low).** Reading storage on the client only avoids a hydration mismatch. The button may flicker once from "not added" to "added".

## Open questions

- Where is the storefront code, and what are the paths of the product card component and the product detail page? (Answered by a repo search before Story 3.)
- Which UI framework and router does the storefront use? (Decides file extensions and the page path.)
- Where does the storefront get its current region id? (Needed by Story 4.)
- Should a `.changeset/` entry be added? Only if the storefront package is published. Verify.
- The exact wording of the limit message and the empty-state message is left to design. It does not change any acceptance criterion.
