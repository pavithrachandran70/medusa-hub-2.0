# Story 04-medusa-appli: Comparison page with remove and Clear All

**Repo:** `medusa-appli` (base branch `develop`)

## Context

This story adds the dedicated page that shows the selected products side by side. It reads the list from Story 1 (`useCompare`) and the product data from Story 2 (`fetchCompareProducts`). It gives customers a remove control per product and a Clear All control. It changes no list logic, no loader logic and no backend.

**Path caveat.** `repo-tree/medusa-appli` and `repo-context/medusa-appli.md` show no storefront application. The paths below follow the HLD and breakdown. They sit under `storefront/` and are all new. If a storefront exists in `medusa-appli` outside the visible tree, keep the same sub-paths under its real root.

- Adjust the page path to the storefront's real routing convention.
- Confirm the UI framework before writing the page. React and `.tsx` are assumed, as in `packages/admin/dashboard`.
- If no storefront exists, this story is blocked (HLD Risk 1).

**Clarification from PR review (comment 4800553007).** The first version of `ComparePage` called `getDefaultDeps()` before rendering anything. `getDefaultDeps()` threw when no `region_id` was in `localStorage`, and during server rendering, when `window` is undefined. With default props the page crashed instead of showing the empty state, even with an empty list. That broke AC4 (empty state) and the AC8 clarification (a fresh browser or device starts with its own empty list and must still open the page). The rule now is:
- The page renders the empty state without any region id and without calling `getDefaultDeps()`.
- The region lookup (`getDefaultDeps()`) runs only inside the fetch effect, and only when there are ids to fetch.
- A missing region id is not a crash. It is handled as a load error with the retry control (see `loadNeededProducts`), and the stored list stays unchanged.

Existing files this story reads but does not change:
- `storefront/src/lib/compare/use-compare.tsx` (Story 1): `useCompare(store?)` returns `{ ids, has, add, remove, clear }`. `ids` keeps the same reference until the list changes.
- `storefront/src/lib/compare/compare-store.ts` (Story 1): the `CompareStore` type, `createCompareStore` and the shared `compareStore`.
- `storefront/src/lib/compare/fetch-compare-products.ts` (Story 2): `fetchCompareProducts`, `StoreProductsClient`, `CompareProductView` and `CompareFetchResult`. It rejects on a failed request and reports `missingIds`.
- `packages/core/js-sdk`: the storefront's `sdk.store.product` is the `client` the loader expects. Verify in `packages/core/js-sdk`.
- `package.json` (root): read the real test command and runner here. `repo-context` leaves it empty. The root jest transform in `define_jest_config.js` matches only `.ts` and `.js` files, so `.tsx` tests need the storefront's own runner. Verify, and do not guess.

## Acceptance Criteria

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

## File plan

### `storefront/src/pages/compare/index.tsx` (new)

The comparison page. It holds no list logic and no loading logic. It calls `useCompare` and `fetchCompareProducts` and renders the result.

Imports: `useEffect`, `useRef` and `useState` from `react`. `useCompare` from `../../lib/compare/use-compare`. `fetchCompareProducts`, `CompareProductView`, `CompareProductPrice` and `StoreProductsClient` from `../../lib/compare/fetch-compare-products`. The `CompareStore` type from `../../lib/compare/compare-store`. Adjust the relative paths or alias to the storefront's convention.

Exports: `ComparePage` as a named export and as the default export, because routers usually want a default. The types are in Interfaces below.

#### Function: `ComparePage`

Signature: `ComparePage({ deps }: ComparePageProps): JSX.Element`. The file is new, so it has no existing callers. The storefront router mounts it with no props, and `deps` is then `undefined`. Tests pass `deps`.

**The component body must not call `getDefaultDeps()` and must not read a region id.** Deps are resolved lazily inside the effect (see `loadNeededProducts`). This is the change required by the PR review.

State and references:
- `const { ids, remove, clear } = useCompare(deps?.store)`. With no store, the shared `compareStore` is used.
- `const [loaded, setLoaded] = useState<Record<string, CompareProductView>>({})`. This is the product data fetched in this page session, keyed by id.
- `const [error, setError] = useState(false)`.
- `const [attempt, setAttempt] = useState(0)`. The retry control increments it.
- `const loadedRef = useRef(loaded)`, set to `loaded` on every render. The effect reads it so it does not depend on `loaded`.
- `const depsRef = useRef(deps)`, set to `deps` on every render. The effect reads it so it does not depend on `deps`.

Derived values on each render:
- `rows = ids.map((id) => loaded[id]).filter(Boolean)`. Rows follow the order of `ids`, not the fetch order.
- `pending = ids.some((id) => !(id in loaded))`.

Render, in this order:
1. `ids.length === 0`: render the empty-state block. It has the text "No products selected for comparison. Use the Compare button on a product to add it." and no `article` elements. No Clear All control. The wording is a design choice and does not change any criterion. This branch needs no region, no deps and no network, so it renders on the server, in a fresh browser, and with no `region_id` stored.
2. Otherwise render a heading, a "Clear All" `<button type="button">` that calls `clear`, and then:
   - if `error`: one `<div role="alert">` with the text "We could not load the comparison. Try again." and a "Try again" `<button type="button">` that calls `setAttempt((n) => n + 1)`. Any columns already loaded still render below it.
   - else if `pending && rows.length === 0`: a `<p role="status">` with the text "Loading comparison…". The empty state is not shown here.
   - one `<CompareColumn>` per row, inside a flex or grid container, so the products sit side by side.

The first client render has `ids` empty, because Story 1's hook returns the empty list until the client reads storage. The page shows the empty state, and the real list appears after hydration. There is no hydration mismatch. Customers may see the empty state flash once (HLD Risk 6). Effects do not run during server rendering, so the lazy deps lookup never runs on the server.

#### Function: `loadNeededProducts` (effect inside `ComparePage`)

A `useEffect` with the dependency list `[ids, attempt]`. It is defined inline and not exported.

1. Set `needed = ids.filter((id) => !(id in loadedRef.current))`.
2. If `needed` is empty, call `setError(false)` and return. Nothing is requested and `getDefaultDeps()` is not called. This covers an empty list, a removal by the customer, and the removal of missing ids, so none of them causes a new request or a region lookup.
3. Set `cancelled = false` and call `setError(false)`.
4. Resolve the deps now, inside a `try`: `const config = depsRef.current ?? getDefaultDeps()`. This is the only place `getDefaultDeps()` is called. If it throws (for example no region id is stored), go to step 6. Do not let the exception escape the effect.
5. Call `config.fetchProducts ?? fetchCompareProducts` with `needed` and `{ regionId: config.regionId, client: config.client, publishableKey: config.publishableKey }`. On success, if not `cancelled`:
   - call `setLoaded((prev) => ({ ...prev, ...Object.fromEntries(products.map((p) => [p.id, p])) }))`;
   - call `remove(id)` for each id in `missingIds`. This frees the slot and keeps no dead id in storage. It shows no error for the rest of the list (HLD ADR-6).
6. On rejection, or when step 4 threw, if not `cancelled`: call `setError(true)`. Do not call `remove`. The stored list stays unchanged.
7. The cleanup function sets `cancelled = true`, so a response for an older `ids` value is ignored.

#### Function: `CompareColumn`

Signature: `CompareColumn({ product, onRemove }: { product: CompareProductView; onRemove: () => void }): JSX.Element` (internal, not exported).

Renders one `<article aria-label={product.title}>` with:
- Image: `<img src={product.image} alt={product.title} />`.
- Title: a heading with `product.title`.
- Price: `formatPrice(product.price)`.
- Variants: when `product.variants.length === 0`, a `<p>` with "No variants". Otherwise a `<ul>` with one `<li>` per variant. Each shows the variant `title` and, when it has options, `"<option title>: <value>"` for each option, joined by ", ". An empty option title shows the value only.
- Availability: a `<p>` with "Available" when `product.available`, otherwise "Unavailable". An unavailable product keeps its column.
- A remove control: `<button type="button" aria-label={"Remove " + product.title + " from comparison"}>Remove</button>` that calls `onRemove`.

The page passes `onRemove={() => remove(product.id)}`.

#### Function: `formatPrice`

Signature: `formatPrice(price: CompareProductPrice | null): string` (internal, not exported).
- `null` returns "Price not available" (the "no price" text of the HLD).
- Otherwise format `price.amount` with `new Intl.NumberFormat(undefined, { style: "currency", currency: price.currencyCode.toUpperCase() }).format(price.amount)`. `amount` is already in the major unit (Story 2), so there is no division.
- Prefix "From " when `price.from` is true. For example, `{ amount: 10, from: true, currencyCode: "usd" }` gives "From $10.00" in an en-US locale.
- An invalid currency code makes `Intl.NumberFormat` throw. Catch it and fall back to `"<amount> <CODE>"`, for example `10 USD`.

#### Function: `getDefaultDeps`

Signature: `getDefaultDeps(): ComparePageDeps` (internal, not exported).

This is the single place that connects the page to the real storefront. It returns the storefront's current region id, the SDK's `sdk.store.product` as `client`, and the publishable key if the SDK is not already configured with it. Nothing about them is visible in the repo tree, so the developer must write it against the real storefront. Verify the region source in the storefront (for example a stored `region_id` read through `readRegionId()`) and the client shape in `packages/core/js-sdk`. Do not invent a region id.

- It may throw when no region id is available, including when `window` is undefined. That is allowed because it is called only from the effect, only when there are ids to fetch, and inside a `try`. The page then shows the load error with the retry control (HLD Risk 4: without a region, prices would be empty, so the page does not fetch without one).
- It must never be called from the component body or from the empty-state path.
- Tests for the default path stub it by leaving `deps` undefined with no stored region (see test 12). Other tests pass `deps` and never reach it.

### `storefront/src/__tests__/compare-page.spec.tsx` (new)

Covers the 13 tests listed under `## Tests`. The file sits outside `pages/`, so a router does not treat it as a route. Adjust to the storefront's test layout.
- The loader is replaced by a `jest.fn` passed through `deps.fetchProducts`. It answers from a small catalog object, so ids outside the catalog come back as `missingIds`.
- The store is a real `createCompareStore` on a fake storage object, passed through `deps.store`. No browser `localStorage` is touched by the `deps` tests.
- Tests 12 and 13 render the page with no `deps` and with an empty `localStorage` (no `region_id`). They use the shared `compareStore`, cleared in `beforeEach`.
- Product-view helpers and the setup helper sit at the top of the file.

### Not touched

- `storefront/src/lib/compare/*` (Stories 1 and 2): the page only calls them.
- `storefront/src/components/compare/compare-button.tsx`, the product card and the detail page (Story 3).
- `packages/medusa`, `packages/modules/*`, `packages/core/*`, `integration-tests/*`: no backend change, and no OAS change.
- Root `package.json`, `jest.config.js`, `define_jest_config.js`: unchanged.
- `.changeset/`: add an entry only if the storefront package is published. Verify.

## Interfaces

```ts
// storefront/src/pages/compare/index.tsx
export type ComparePageDeps = {
  regionId: string
  client: StoreProductsClient // fits sdk.store.product; verify in packages/core/js-sdk
  publishableKey?: string
  fetchProducts?: typeof fetchCompareProducts // default: fetchCompareProducts (injected in tests)
  store?: CompareStore // default: the shared compareStore (injected in tests)
}

export type ComparePageProps = {
  deps?: ComparePageDeps // default: resolved lazily by getDefaultDeps(), only when ids need fetching
}

export function ComparePage(props: ComparePageProps): JSX.Element
export default ComparePage
```

Used from Stories 1 and 2, unchanged:

```ts
// use-compare.tsx
export function useCompare(store?: CompareStore): {
  ids: readonly string[]
  has: (productId: string) => boolean
  add: (productId: string) => AddResult
  remove: (productId: string) => void
  clear: () => void
}

// fetch-compare-products.ts
export function fetchCompareProducts(
  ids: readonly string[],
  options: CompareFetchOptions
): Promise<{ products: CompareProductView[]; missingIds: string[] }>

export type CompareProductView = {
  id: string
  title: string
  image: string
  price: { amount: number; currencyCode: string; from: boolean } | null
  variants: { id: string; title: string; options: { title: string; value: string }[] }[]
  available: boolean
}
```

## Algorithm notes

- **Source of truth:** the list is `ids` from Story 1. The page keeps only a cache of fetched product views. It never writes the list except through `remove` and `clear`.
- **Display order:** columns follow `ids`, found in the cache by id. The fetch order does not matter. An id not yet in the cache gets no column.
- **Deps are lazy (PR review):** `getDefaultDeps()` and the region lookup run only inside the effect, only when `needed` is not empty. The empty state, the first client render, server rendering and a fresh browser with no stored region therefore never touch a region id. This keeps AC4 and the AC8 clarification true.
- **No region while ids exist:** if the list holds ids but no region can be found, `getDefaultDeps()` throws inside the effect's `try`. The page shows the one error message with the retry control and does not call `remove`, so the customer's list is kept. It does not crash.
- **Fetch only what is missing:** the effect requests only the ids that are not in the cache.
  - A removal by the customer needs no request, because the remaining ids are all cached.
  - The `remove` calls for missing ids change `ids`, and the effect runs again and finds nothing to fetch, so there is no request loop.
  - Retry fetches only the ids still missing.
  - The cache lives for the page session. A fresh mount fetches again, so price and availability are fresh (HLD ADR-1).
- **Missing ids (AC5, HLD ADR-6):** the loader reports them in `missingIds` only on a successful response. The page then calls `remove` for each. No error is shown, and the other columns stay. If every id is missing, `ids` becomes empty and the page shows the empty state.
- **Failed request (HLD ADR-6):** the loader rejects. The page shows one alert with a retry control and does not call `remove`. The stored list is unchanged, so a retry or a later visit still has the customer's selection.
- **Remove (AC6):** `remove(id)` updates the store, which writes storage and notifies subscribers. `ids` changes, so the column disappears and the others remain. No product data is lost for the other columns.
- **Re-add (AC6, covered by this story's test 8):** the Compare button (Story 3) calls `add`. After a removal the id is no longer in `ids`, so `add` returns `added` while the list holds fewer than 4 products. The list refuses a fifth, different product at 4 with `limit_reached`. This story adds no logic for it and only verifies it with the real store.
- **Clear All (AC7):** `clear()` writes an empty `ids` list, so `ids` becomes empty and the page renders the empty state. The cache may keep old views, but nothing renders them. A later add of the same product shows the cached view for that session. This is acceptable and is not a new rule.
- **Persistence (AC8):** the page adds no storage code. A fresh mount on the same storage gets the same `ids` from Story 1's store, fetches the product data and shows the same products in the same order.
- **Empty state versus loading:** the empty state shows only when `ids` is empty. While ids are being fetched and no column is ready, the page shows the loading status and not the empty state.
- **Unavailable and no variants (AC5):** both come from Story 2's view (`available`, `variants`). The page only renders them. An unavailable product keeps its column, and an empty `variants` list shows "No variants".

## Tests

There are 13 tests, all in `storefront/src/__tests__/compare-page.spec.tsx`. Tests 1 to 11 are the original 11 from the breakdown. Tests 12 and 13 are added for the PR review fix and clarify AC4 and the AC8 clarification. They add no new acceptance criterion. The runner here is jest with `@testing-library/react`, `@testing-library/user-event` and `@testing-library/jest-dom` from the root `package.json`. Verify the storefront runner, the jsdom setup and that the jest-dom matchers are registered (`toBeInTheDocument`, `toHaveAttribute`). Only the docblock and `jest.fn` would change under vitest.

Mapping of tests to this story's acceptance criteria and to the ticket ACs:

| # | Test | Story AC | Ticket AC |
|---|---|---|---|
| 1 | An empty list shows the empty state and no columns | 2 | AC4 |
| 2 | One column per stored id, in the order of the ids | 1 | AC4 |
| 3 | Each column shows image, title, price, variants and availability | 3 | AC5 |
| 4 | An unavailable product stays on the page and shows "Unavailable" | 4 | AC5 |
| 5 | A product with no variants shows the "no variants" message | 5 | AC5 |
| 6 | Ids in `missingIds` are left out with no error, and removed from the list | 6 | AC5 |
| 7 | Removing one product removes it from the page and from storage; the others remain | 7 | AC6 |
| 8 | A removed product can be added again, and a fifth, different product is still refused at 4 | 8 | AC6, AC2 |
| 9 | Clear All empties the list and storage, and the page shows the empty state | 9 | AC7 |
| 10 | A failed request shows one error message with a retry control, and the stored list is unchanged | 6 (error path, HLD ADR-6) | AC5 |
| 11 | Mounting the page again on the same storage shows the same products in the same order (reload keeps the selection) | 10 | AC8 |
| 12 | With default props (no `deps`), an empty list and no stored region, the page shows the empty state and does not throw | 2 | AC4, AC8 (fresh browser) |
| 13 | With default props and ids in the list but no stored region, the page shows the error with a retry control, does not throw, and keeps the stored list | 6 (error path) | AC5, AC8 |

Planner focus cases:
- **Fifth product:** test 8 checks `add("e")` returns `limit_reached` and leaves the list at 4. Story 1 tests 2 and 4 and Story 3 tests 3 and 5 also cover it where the logic and the button live.
- **Repeated add:** the add and duplicate logic belongs to Stories 1 and 3 (Story 1 tests 3 and 4, Story 3 tests 4 and 5). This page adds no add logic, so it has no separate repeated-add test.
- **Reload that keeps the selection:** test 11.
- **Ticket AC1:** Story 3 owns the Compare button.

```tsx
/**
 * @jest-environment jsdom
 */
import { render, screen, waitFor, within } from "@testing-library/react"
import userEvent from "@testing-library/user-event"
import { COMPARE_STORAGE_KEY } from "../lib/compare/constants"
import {
  compareStore,
  createCompareStore,
} from "../lib/compare/compare-store"
import { CompareProductView } from "../lib/compare/fetch-compare-products"
import { ComparePage } from "../pages/compare/index"

const createFakeStorage = () => {
  const data = new Map<string, string>()
  return {
    data,
    getItem: (key: string) => (data.has(key) ? (data.get(key) as string) : null),
    setItem: (key: string, value: string) => {
      data.set(key, value)
    },
  }
}

const view = (
  id: string,
  overrides: Partial<CompareProductView> = {}
): CompareProductView => ({
  id,
  title: `Title ${id}`,
  image: `https://img.test/${id}.png`,
  price: { amount: 10, currencyCode: "usd", from: false },
  variants: [
    {
      id: `${id}_v1`,
      title: "Medium",
      options: [{ title: "Size", value: "M" }],
    },
  ],
  available: true,
  ...overrides,
})

const setup = (
  ids: string[],
  catalog: Record<string, CompareProductView>,
  storage = createFakeStorage()
) => {
  const store = createCompareStore({ storage, eventTarget: null })
  ids.forEach((id) => store.add(id))

  const fetchProducts = jest.fn(async (requested: readonly string[]) => ({
    products: requested.filter((id) => catalog[id]).map((id) => catalog[id]),
    missingIds: requested.filter((id) => !catalog[id]),
  }))

  const deps = {
    regionId: "reg_1",
    client: { list: jest.fn() },
    publishableKey: "pk_test",
    fetchProducts: fetchProducts as any,
    store,
  }

  return { storage, store, fetchProducts, deps }
}

const columns = () => screen.queryAllByRole("article")

describe("ComparePage", () => {
  it("shows the empty state and no columns for an empty list", () => {
    const { deps, fetchProducts } = setup([], {})

    render(<ComparePage deps={deps} />)

    expect(screen.getByText(/no products selected/i)).toBeInTheDocument()
    expect(columns()).toHaveLength(0)
    expect(fetchProducts).not.toHaveBeenCalled()
    expect(screen.queryByRole("button", { name: /clear all/i })).toBeNull()
  })

  it("shows one column per stored id, in the order of the ids", async () => {
    const catalog = { p3: view("p3"), p1: view("p1"), p2: view("p2") }
    const { deps } = setup(["p1", "p2", "p3"], catalog)

    render(<ComparePage deps={deps} />)

    await waitFor(() => expect(columns()).toHaveLength(3))
    expect(columns().map((c) => c.getAttribute("aria-label"))).toEqual([
      "Title p1",
      "Title p2",
      "Title p3",
    ])
  })

  it("shows image, title, price, variants and availability in each column", async () => {
    const { deps } = setup(["p1"], { p1: view("p1") })

    render(<ComparePage deps={deps} />)

    const column = within(await screen.findByRole("article"))
    expect(column.getByRole("img", { name: "Title p1" })).toHaveAttribute(
      "src",
      "https://img.test/p1.png"
    )
    expect(column.getByRole("heading", { name: "Title p1" })).toBeInTheDocument()
    expect(column.getByText(/10\.00/)).toBeInTheDocument()
    expect(column.getByText(/Medium/)).toBeInTheDocument()
    expect(column.getByText(/Size: M/)).toBeInTheDocument()
    expect(column.getByText("Available")).toBeInTheDocument()
  })

  it("keeps an unavailable product on the page and shows Unavailable", async () => {
    const { deps } = setup(["p1"], { p1: view("p1", { available: false }) })

    render(<ComparePage deps={deps} />)

    const column = within(await screen.findByRole("article"))
    expect(column.getByText("Unavailable")).toBeInTheDocument()
  })

  it("shows a no variants message for a product with no variants", async () => {
    const { deps } = setup(["p1"], {
      p1: view("p1", { variants: [], available: false, price: null }),
    })

    render(<ComparePage deps={deps} />)

    const column = within(await screen.findByRole("article"))
    expect(column.getByText(/no variants/i)).toBeInTheDocument()
    expect(column.getByText(/price not available/i)).toBeInTheDocument()
  })

  it("leaves out ids in missingIds with no error and removes them from the list", async () => {
    const { deps, store, storage } = setup(["p1", "gone", "p2"], {
      p1: view("p1"),
      p2: view("p2"),
    })

    render(<ComparePage deps={deps} />)

    await waitFor(() => expect(columns()).toHaveLength(2))
    await waitFor(() => expect(store.getIds()).toEqual(["p1", "p2"]))
    expect(screen.queryByRole("alert")).toBeNull()
    expect(storage.data.get(COMPARE_STORAGE_KEY)).toBe(
      JSON.stringify({ version: 1, ids: ["p1", "p2"] })
    )
  })

  it("removes one product from the page and from storage and keeps the others", async () => {
    const { deps, store, storage, fetchProducts } = setup(["p1", "p2", "p3"], {
      p1: view("p1"),
      p2: view("p2"),
      p3: view("p3"),
    })

    render(<ComparePage deps={deps} />)
    await waitFor(() => expect(columns()).toHaveLength(3))

    await userEvent.click(
      screen.getByRole("button", { name: "Remove Title p2 from comparison" })
    )

    await waitFor(() => expect(columns()).toHaveLength(2))
    expect(columns().map((c) => c.getAttribute("aria-label"))).toEqual([
      "Title p1",
      "Title p3",
    ])
    expect(store.getIds()).toEqual(["p1", "p3"])
    expect(storage.data.get(COMPARE_STORAGE_KEY)).toBe(
      JSON.stringify({ version: 1, ids: ["p1", "p3"] })
    )
    expect(fetchProducts).toHaveBeenCalledTimes(1)
  })

  it("lets a removed product be added again and still refuses a fifth different product at 4", async () => {
    const catalog = {
      a: view("a"),
      b: view("b"),
      c: view("c"),
      d: view("d"),
    }
    const { deps, store } = setup(["a", "b", "c", "d"], catalog)

    render(<ComparePage deps={deps} />)
    await waitFor(() => expect(columns()).toHaveLength(4))

    await userEvent.click(
      screen.getByRole("button", { name: "Remove Title b from comparison" })
    )
    await waitFor(() => expect(columns()).toHaveLength(3))

    expect(store.add("b")).toBe("added")
    await waitFor(() => expect(columns()).toHaveLength(4))
    expect(store.add("e")).toBe("limit_reached")
    expect(store.getIds()).toEqual(["a", "c", "d", "b"])
  })

  it("empties the list and storage with Clear All and shows the empty state", async () => {
    const { deps, store, storage } = setup(["p1", "p2"], {
      p1: view("p1"),
      p2: view("p2"),
    })

    render(<ComparePage deps={deps} />)
    await waitFor(() => expect(columns()).toHaveLength(2))

    await userEvent.click(screen.getByRole("button", { name: /clear all/i }))

    await waitFor(() => expect(columns()).toHaveLength(0))
    expect(screen.getByText(/no products selected/i)).toBeInTheDocument()
    expect(store.getIds()).toEqual([])
    expect(storage.data.get(COMPARE_STORAGE_KEY)).toBe(
      JSON.stringify({ version: 1, ids: [] })
    )
  })

  it("shows one error message with a retry control when the request fails and keeps the stored list", async () => {
    const { deps, store, storage, fetchProducts } = setup(["p1", "p2"], {
      p1: view("p1"),
      p2: view("p2"),
    })
    fetchProducts.mockRejectedValueOnce(new Error("boom"))
    const stored = storage.data.get(COMPARE_STORAGE_KEY)

    render(<ComparePage deps={deps} />)

    expect(await screen.findAllByRole("alert")).toHaveLength(1)
    expect(screen.getByRole("button", { name: /try again/i })).toBeInTheDocument()
    expect(columns()).toHaveLength(0)
    expect(store.getIds()).toEqual(["p1", "p2"])
    expect(storage.data.get(COMPARE_STORAGE_KEY)).toBe(stored)

    await userEvent.click(screen.getByRole("button", { name: /try again/i }))

    await waitFor(() => expect(columns()).toHaveLength(2))
    expect(screen.queryByRole("alert")).toBeNull()
  })

  it("shows the same products when the page is mounted again on the same storage", async () => {
    const catalog = { p1: view("p1"), p2: view("p2") }
    const first = setup(["p2", "p1"], catalog)

    const { unmount } = render(<ComparePage deps={first.deps} />)
    await waitFor(() => expect(columns()).toHaveLength(2))
    unmount()

    const second = setup([], catalog, first.storage)
    expect(second.store.getIds()).toEqual(["p2", "p1"])

    render(<ComparePage deps={second.deps} />)

    await waitFor(() => expect(columns()).toHaveLength(2))
    expect(columns().map((c) => c.getAttribute("aria-label"))).toEqual([
      "Title p2",
      "Title p1",
    ])
  })

  describe("default props with no stored region (PR review fix)", () => {
    beforeEach(() => {
      window.localStorage.clear()
      compareStore.clear()
    })

    it("shows the empty state and does not throw when the list is empty and no region is stored", () => {
      // No deps and no region_id in localStorage: a fresh browser or device.
      expect(() => render(<ComparePage />)).not.toThrow()

      expect(screen.getByText(/no products selected/i)).toBeInTheDocument()
      expect(columns()).toHaveLength(0)
      expect(screen.queryByRole("alert")).toBeNull()
    })

    it("shows the error with a retry control, does not throw and keeps the list when ids exist but no region is stored", async () => {
      compareStore.add("p1")
      compareStore.add("p2")
      const stored = window.localStorage.getItem(COMPARE_STORAGE_KEY)

      expect(() => render(<ComparePage />)).not.toThrow()

      expect(await screen.findAllByRole("alert")).toHaveLength(1)
      expect(
        screen.getByRole("button", { name: /try again/i })
      ).toBeInTheDocument()
      expect(columns()).toHaveLength(0)
      expect(compareStore.getIds()).toEqual(["p1", "p2"])
      expect(window.localStorage.getItem(COMPARE_STORAGE_KEY)).toBe(stored)
    })
  })
})
```

## Dependencies

- Story 1: provides the list, `remove`, `clear`, `useCompare`, `createCompareStore` and `CompareStore`.
- Story 2: provides `fetchCompareProducts`, `CompareProductView`, `StoreProductsClient` and the availability rule.

## Out of Scope

- The Compare button on cards and the detail page: Story 3.
- The store logic, storage and loader logic: Stories 1 and 2. This story only calls them.
