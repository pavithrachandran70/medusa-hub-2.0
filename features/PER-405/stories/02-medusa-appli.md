# Story 02-medusa-appli: Compare product data loads from the store API with display fields and availability

**Repo:** `medusa-appli` (base branch `develop`)

## Context

The comparison page stores only product ids (Story 1). It needs a loader that turns those ids into the data to display. This story builds the loader and the availability rule. It has no UI code and makes no backend change. Story 4 is its only caller. The loader reports ids the store no longer returns, and Story 4 decides what to do about them.

**Path caveat.** `repo-tree/medusa-appli` and `repo-context/medusa-appli.md` show no storefront application. The paths below follow the HLD and breakdown. They sit under `storefront/` and are all new. If a storefront exists in `medusa-appli` outside the visible tree, keep the same sub-paths under its real root. Check this with a search for the product card component before starting. The loader has no UI imports, so it moves unchanged.

Existing files this story reads but does not change:
- `packages/core/js-sdk` (the `@medusajs/js-sdk` package): verify how `sdk.store.product.list` takes its query and headers. The loader's `StoreProductsClient` type is shaped to fit it.
- `packages/core/types` (the store product type): verify field names such as `calculated_price`, `inventory_quantity`, `manage_inventory` and `allow_backorder`.
- `packages/medusa` (the `GET /store/products` route): verify that the `id` filter and the listed `fields` are accepted.
- `integration-tests/http/__tests__/product/store/product.spec.ts`: shows real responses. It confirms that `inventory_quantity` appears only with a publishable key linked to a sales channel.
- `package.json` (root): read the real test command from here. `repo-context` leaves it empty.

## Acceptance Criteria

1. Given the comparison page shows a product, then its image, title, price, variants and availability are available to display. (AC5)
2. Given a product is unavailable, then it is still returned and its availability is unavailable. (AC5)
3. Given a product has no variants, then it is still returned with an empty variants list, and its availability is unavailable. (AC5)
4. Given a stored product no longer exists in the store, then it is left out of the products and reported as missing, with no error for the rest of the list. (AC5)

## File plan

### `storefront/src/lib/compare/fetch-compare-products.ts` (new)

Loader and mapping logic. It has no UI imports and does not import Story 1 files. It defines its own minimal structural types for the API response, so it does not depend on the storefront framework. It may be swapped for `HttpTypes.StoreProduct` from `@medusajs/types` once the storefront is confirmed. Verify in `packages/core/types`.

Exports:
- `PLACEHOLDER_IMAGE`: a constant string holding an inline `data:image/svg+xml,...` URI of a neutral grey square. It needs no asset file.
- `COMPARE_PRODUCT_FIELDS`: a `readonly string[]` with the exact field list below.
- Types in Interfaces below.
- `fetchCompareProducts`.

`COMPARE_PRODUCT_FIELDS` (the HLD list, in this order):
`id`, `title`, `handle`, `thumbnail`, `images.url`, `variants.id`, `variants.title`, `variants.options.value`, `variants.options.option.title`, `variants.calculated_price`, `variants.inventory_quantity`, `variants.manage_inventory`, `variants.allow_backorder`.

#### Function: `fetchCompareProducts`

Signature: `fetchCompareProducts(ids: readonly string[], options: CompareFetchOptions): Promise<CompareFetchResult>`. It is `async`. It has no existing callers, because the file is new. Story 4 is the only caller. It passes the ids from `useCompare`, the storefront's region id, the storefront's `sdk.store.product` as `client`, and the publishable key.

Steps:
1. Build `uniqueIds` from `ids`, removing repeats and keeping the first occurrence and its order.
2. If `uniqueIds` is empty, return `{ products: [], missingIds: [] }` without calling the client.
3. Call `options.client.list(query, headers)`. Do not catch errors.
   - `query = { id: uniqueIds, region_id: options.regionId, fields: COMPARE_PRODUCT_FIELDS.join(","), limit: uniqueIds.length }`.
   - `headers` is `{ "x-publishable-api-key": options.publishableKey }` when `publishableKey` is set. Otherwise it is `undefined`, and the SDK's own configured key applies. Verify the header name in `packages/core/js-sdk` and `packages/medusa`.
4. Build `byId` as a `Map` from the response's `products`, keyed by `id`. Response products whose id is not in `uniqueIds` are ignored.
5. Walk `uniqueIds` in order:
   - If `byId` has the id, push `toCompareProductView(raw, placeholder)` to `products`.
   - Otherwise push the id to `missingIds`.
6. Return `{ products, missingIds }`.

A rejected `client.list` rejects `fetchCompareProducts` with the same error. The loader never removes ids and never touches storage.

#### Function: `toCompareProductView`

Signature: `toCompareProductView(raw: StoreProductRaw, placeholder: string): CompareProductView` (internal, not exported).

Returns `{ id: raw.id, title: raw.title, image: pickImage(raw, placeholder), price: buildPrice(raw.variants), variants: buildVariants(raw.variants), available: isProductAvailable(raw.variants) }`. Here `raw.variants` is read as `raw.variants ?? []`. A product with no `variants` key behaves the same as one with an empty list.

#### Function: `pickImage`

Signature: `pickImage(raw: StoreProductRaw, placeholder: string): string` (internal).
- If `raw.thumbnail` is a non-empty string, return it.
- Else if `raw.images?.[0]?.url` is a non-empty string, return it.
- Else return `placeholder`.

#### Function: `buildPrice`

Signature: `buildPrice(variants: StoreVariantRaw[]): CompareProductPrice | null` (internal).
- Collect the variants whose `calculated_price?.calculated_amount` is a number. Keep each amount with its `calculated_price.currency_code`.
- If none, return `null`. The page shows its "no price" text.
- Pick the entry with the lowest amount. Return `{ amount, currencyCode, from }`.
- `from` is `true` when at least two collected amounts differ. It is `false` when all of them are equal.
- All variants carry the same currency because the request sends `region_id`. If currencies ever differ, the currency of the lowest-amount entry is used. This is not a new rule.
- `amount` is the raw `calculated_amount`, in the major unit that Medusa v2 returns. Formatting belongs to Story 4.

#### Function: `buildVariants`

Signature: `buildVariants(variants: StoreVariantRaw[]): CompareVariantView[]` (internal).
- Map each variant to `{ id, title, options }`.
- `options` is `(variant.options ?? []).map((o) => ({ title: o.option?.title ?? "", value: o.value }))`.
- An empty input gives an empty list. Story 4 turns that into the "no variants" message.

#### Function: `isVariantAvailable`

Signature: `isVariantAvailable(variant: StoreVariantRaw): boolean` (internal).
- Return `true` when any of these holds:
  - `variant.manage_inventory === false`;
  - `variant.allow_backorder === true`;
  - `(variant.inventory_quantity ?? 0) > 0`.
- Otherwise return `false`.
- A missing `inventory_quantity` counts as 0. With `manage_inventory: true` it makes the variant unavailable (HLD Risk 3).
- A missing `manage_inventory` does not count as `false`, so it never makes a variant available on its own.

#### Function: `isProductAvailable`

Signature: `isProductAvailable(variants: StoreVariantRaw[]): boolean` (internal).
- Return `variants.some(isVariantAvailable)`. An empty list returns `false`, so a product with no variants is unavailable (HLD ADR-4).

### `storefront/src/lib/compare/__tests__/fetch-compare-products.spec.ts` (new)

Covers the 13 tests listed in the breakdown Verification Approach. The test code is under `## Tests`, and the mapping of tests to acceptance criteria is in the table there.
- It builds a mock `client` with `list: jest.fn()` and passes it in `options`, so there are no network calls and no SDK import.
- Product and variant fixture helpers sit at the top of the file.

### Not touched

- `packages/medusa`, `packages/modules/*`, `packages/core/*`, `integration-tests/*`: no backend change, and no OAS change.
- `storefront/src/lib/compare/compare-store.ts` and `use-compare.tsx`: Story 1. This story does not import them.
- The comparison page, the Compare button, the product card and the detail page: Stories 3 and 4.
- Root `package.json`, `jest.config.js`, `define_jest_config.js`: not changed. Verify how the storefront runs its tests, as Story 1 does.

## Interfaces

```ts
// fetch-compare-products.ts
export const PLACEHOLDER_IMAGE: string
export const COMPARE_PRODUCT_FIELDS: readonly string[]

export type StoreVariantRaw = {
  id: string
  title?: string | null
  options?: { value: string; option?: { title?: string | null } | null }[] | null
  calculated_price?: {
    calculated_amount?: number | null
    currency_code?: string | null
  } | null
  inventory_quantity?: number | null
  manage_inventory?: boolean | null
  allow_backorder?: boolean | null
}

export type StoreProductRaw = {
  id: string
  title: string
  handle?: string | null
  thumbnail?: string | null
  images?: { url: string }[] | null
  variants?: StoreVariantRaw[] | null
}

// Fits sdk.store.product from @medusajs/js-sdk. Verify in packages/core/js-sdk.
export type StoreProductsClient = {
  list(
    query: Record<string, unknown>,
    headers?: Record<string, string>
  ): Promise<{ products: StoreProductRaw[] }>
}

export type CompareFetchOptions = {
  regionId: string
  client: StoreProductsClient
  publishableKey?: string
  placeholderImage?: string // default PLACEHOLDER_IMAGE
}

export type CompareProductPrice = {
  amount: number
  currencyCode: string
  from: boolean // true when variant prices differ
}

export type CompareVariantView = {
  id: string
  title: string
  options: { title: string; value: string }[]
}

export type CompareProductView = {
  id: string
  title: string
  image: string
  price: CompareProductPrice | null // null: no variant has a price
  variants: CompareVariantView[] // empty: the page shows "no variants"
  available: boolean
}

export type CompareFetchResult = {
  products: CompareProductView[]
  missingIds: string[]
}

export function fetchCompareProducts(
  ids: readonly string[],
  options: CompareFetchOptions
): Promise<CompareFetchResult>
```

`title` on a variant view falls back to `""` when the API gives `null` or nothing. The page decides what to show for an empty title.

## Algorithm notes

- **Order:** products follow the order of `ids`, not the response order (HLD "Stored products that no longer exist"). Repeated ids are collapsed to their first position.
- **Missing ids:** an id requested but absent from a successful response goes to `missingIds`. This covers deleted, unpublished and sales-channel-hidden products. It is not an error, and the other products are still returned (ticket AC5).
- **Failure:** a failed request rejects and nothing else happens. The page shows one error with a retry control and keeps the stored list. The loader cannot tell "gone" from "request failed" unless it rejects, which is why it must not swallow errors (HLD ADR-6).
- **Request size:** the list holds at most 4 ids (Story 1), so one request is enough. `limit` is set to the number of ids so the default page size never cuts the result.
- **Availability:** a variant is available when `manage_inventory` is `false`, or `allow_backorder` is `true`, or `inventory_quantity > 0`. A product is available when at least one variant is. A product with no variants is unavailable. Worked values:
  - `{ manage_inventory: false, inventory_quantity: 0 }` is available;
  - `{ manage_inventory: true, allow_backorder: true, inventory_quantity: 0 }` is available;
  - `{ manage_inventory: true, inventory_quantity: 3 }` is available;
  - `{ manage_inventory: true, inventory_quantity: 0 }` is unavailable;
  - `{ manage_inventory: true }` with no quantity is unavailable.
- **Price:** the lowest `calculated_amount` among variants that have one. `from` is true only when the amounts are not all equal. For example, amounts 10 and 25 give `{ amount: 10, from: true }`. Amounts 10 and 10 give `{ amount: 10, from: false }`. No priced variant gives `null`.
- **Image:** `thumbnail`, then the first `images[].url`, then `PLACEHOLDER_IMAGE`. Empty strings count as missing.
- **Inventory field risk (HLD Risk 3):** `inventory_quantity` is returned only for a publishable key linked to a sales channel. Test 9 fixes the loader's behaviour when it is absent. The dev confirms it against a real response before merging.
- **Region risk (HLD Risk 4):** without `region_id`, `calculated_price` is empty and every price is `null`. The loader always sends `regionId`, and it is a required option.

## Tests

The file is `storefront/src/lib/compare/__tests__/fetch-compare-products.spec.ts`. It has 13 tests, matching the breakdown Verification Approach count for this story. It uses jest globals, as Story 1 does. Verify the storefront runner. Only `jest.fn` would change if it were vitest.

All of this story's criteria belong to ticket AC5. The other ticket ACs the planner asked to cover are tested in the stories that own them, so none is repeated here:
- A fifth product and a repeated add (ticket AC2, AC3): Story 1 tests 2 to 4 and Story 3 tests 3 to 5.
- A reload that keeps the selection (ticket AC8): Story 1 test 7 and Story 4 test 11.

Mapping of tests to this story's acceptance criteria:

| # | Test | Story AC | Ticket AC |
|---|---|---|---|
| 1 | Request goes to `GET /store/products` with the `id` filter, `region_id`, publishable key header and the listed fields | 1 | AC5 |
| 2 | Image uses `thumbnail`, else the first `images[].url`, else the placeholder | 1 | AC5 |
| 3 | Price is the lowest amount, flagged "from" when prices differ, and `null` when none exist | 1 | AC5 |
| 4 | Variants map to a title with option values | 1 | AC5 |
| 5 | `manage_inventory: false` makes the product available | 1 | AC5 |
| 6 | `allow_backorder: true` makes the product available | 1 | AC5 |
| 7 | `inventory_quantity > 0` makes it available; all variants at 0 make it unavailable and still returned | 2 | AC5 |
| 8 | Product with no variants is returned, unavailable, with an empty variants list | 3 | AC5 |
| 9 | `manage_inventory: true` with a missing `inventory_quantity` is unavailable, and the product is still returned | 2 | AC5 |
| 10 | Output order follows `ids`, not the response order | 1 | AC5 |
| 11 | Ids absent from the response go to `missingIds`, with no error | 4 | AC5 |
| 12 | A failed request rejects with the error and nothing is swallowed | 4 | AC5 |
| 13 | An empty `ids` list makes no request and returns empty results | 4 | AC5 |

Tests 12 and 13 support criterion 4. The loader must reject on failure so the page can tell "gone" from "request failed" (HLD ADR-6), and an empty list must not cause a request.

```ts
import {
  COMPARE_PRODUCT_FIELDS,
  fetchCompareProducts,
  PLACEHOLDER_IMAGE,
  StoreProductRaw,
  StoreVariantRaw,
} from "../fetch-compare-products"

const variant = (overrides: Partial<StoreVariantRaw> = {}): StoreVariantRaw => ({
  id: "var_1",
  title: "Medium",
  options: [{ value: "M", option: { title: "Size" } }],
  calculated_price: { calculated_amount: 10, currency_code: "usd" },
  inventory_quantity: 5,
  manage_inventory: true,
  allow_backorder: false,
  ...overrides,
})

const product = (
  id: string,
  overrides: Partial<StoreProductRaw> = {}
): StoreProductRaw => ({
  id,
  title: `Title ${id}`,
  handle: id,
  thumbnail: "https://img.test/thumb.png",
  images: [{ url: "https://img.test/first.png" }],
  variants: [variant({ id: `${id}_v1` })],
  ...overrides,
})

const setup = (products: StoreProductRaw[]) => {
  const client = { list: jest.fn().mockResolvedValue({ products }) }
  const options = {
    regionId: "reg_1",
    client,
    publishableKey: "pk_test",
  }
  return { client, options }
}

describe("fetchCompareProducts", () => {
  it("requests GET /store/products with the id filter, region, publishable key and fields", async () => {
    const { client, options } = setup([product("p1"), product("p2")])

    await fetchCompareProducts(["p1", "p2"], options)

    expect(client.list).toHaveBeenCalledTimes(1)
    const [query, headers] = client.list.mock.calls[0]
    expect(query.id).toEqual(["p1", "p2"])
    expect(query.region_id).toBe("reg_1")
    expect(String(query.fields).split(",")).toEqual([
      "id",
      "title",
      "handle",
      "thumbnail",
      "images.url",
      "variants.id",
      "variants.title",
      "variants.options.value",
      "variants.options.option.title",
      "variants.calculated_price",
      "variants.inventory_quantity",
      "variants.manage_inventory",
      "variants.allow_backorder",
    ])
    expect(String(query.fields)).toBe(COMPARE_PRODUCT_FIELDS.join(","))
    expect(headers).toEqual({ "x-publishable-api-key": "pk_test" })
  })

  it("uses the thumbnail, else the first image, else the placeholder", async () => {
    const { options } = setup([
      product("p1"),
      product("p2", { thumbnail: null }),
      product("p3", { thumbnail: "", images: [] }),
    ])

    const { products } = await fetchCompareProducts(["p1", "p2", "p3"], options)

    expect(products[0].image).toBe("https://img.test/thumb.png")
    expect(products[1].image).toBe("https://img.test/first.png")
    expect(products[2].image).toBe(PLACEHOLDER_IMAGE)
  })

  it("prices at the lowest amount, flags from when prices differ, and returns null with no price", async () => {
    const { options } = setup([
      product("p1", {
        variants: [
          variant({
            id: "a",
            calculated_price: { calculated_amount: 25, currency_code: "usd" },
          }),
          variant({
            id: "b",
            calculated_price: { calculated_amount: 10, currency_code: "usd" },
          }),
        ],
      }),
      product("p2", {
        variants: [
          variant({ id: "c" }),
          variant({ id: "d" }),
        ],
      }),
      product("p3", {
        variants: [variant({ id: "e", calculated_price: null })],
      }),
    ])

    const { products } = await fetchCompareProducts(["p1", "p2", "p3"], options)

    expect(products[0].price).toEqual({
      amount: 10,
      currencyCode: "usd",
      from: true,
    })
    expect(products[1].price).toEqual({
      amount: 10,
      currencyCode: "usd",
      from: false,
    })
    expect(products[2].price).toBeNull()
  })

  it("maps each variant to a title with its option values", async () => {
    const { options } = setup([
      product("p1", {
        variants: [
          variant({
            id: "v_a",
            title: "Large / Red",
            options: [
              { value: "L", option: { title: "Size" } },
              { value: "Red", option: { title: "Color" } },
            ],
          }),
        ],
      }),
    ])

    const { products } = await fetchCompareProducts(["p1"], options)

    expect(products[0].variants).toEqual([
      {
        id: "v_a",
        title: "Large / Red",
        options: [
          { title: "Size", value: "L" },
          { title: "Color", value: "Red" },
        ],
      },
    ])
  })

  it("treats a variant with manage_inventory false as available", async () => {
    const { options } = setup([
      product("p1", {
        variants: [variant({ manage_inventory: false, inventory_quantity: 0 })],
      }),
    ])

    const { products } = await fetchCompareProducts(["p1"], options)

    expect(products[0].available).toBe(true)
  })

  it("treats a variant with allow_backorder true as available", async () => {
    const { options } = setup([
      product("p1", {
        variants: [
          variant({
            manage_inventory: true,
            allow_backorder: true,
            inventory_quantity: 0,
          }),
        ],
      }),
    ])

    const { products } = await fetchCompareProducts(["p1"], options)

    expect(products[0].available).toBe(true)
  })

  it("is available when inventory_quantity > 0 and unavailable when all variants are at 0", async () => {
    const { options } = setup([
      product("p1", {
        variants: [
          variant({ id: "a", inventory_quantity: 0 }),
          variant({ id: "b", inventory_quantity: 3 }),
        ],
      }),
      product("p2", {
        variants: [
          variant({ id: "c", inventory_quantity: 0 }),
          variant({ id: "d", inventory_quantity: 0 }),
        ],
      }),
    ])

    const { products } = await fetchCompareProducts(["p1", "p2"], options)

    expect(products[0].available).toBe(true)
    expect(products[1].available).toBe(false)
    expect(products[1].variants).toHaveLength(2)
  })

  it("returns a product with no variants as unavailable with an empty variants list", async () => {
    const { options } = setup([
      product("p1", { variants: [] }),
      product("p2", { variants: null }),
    ])

    const { products, missingIds } = await fetchCompareProducts(
      ["p1", "p2"],
      options
    )

    expect(missingIds).toEqual([])
    expect(products).toHaveLength(2)
    products.forEach((p) => {
      expect(p.variants).toEqual([])
      expect(p.available).toBe(false)
      expect(p.price).toBeNull()
    })
  })

  it("counts manage_inventory true with a missing inventory_quantity as unavailable", async () => {
    const { options } = setup([
      product("p1", {
        variants: [
          variant({ manage_inventory: true, inventory_quantity: undefined }),
        ],
      }),
    ])

    const { products } = await fetchCompareProducts(["p1"], options)

    expect(products).toHaveLength(1)
    expect(products[0].available).toBe(false)
  })

  it("returns products in the order of ids, not the response order", async () => {
    const { options } = setup([product("p3"), product("p1"), product("p2")])

    const { products } = await fetchCompareProducts(["p1", "p2", "p3"], options)

    expect(products.map((p) => p.id)).toEqual(["p1", "p2", "p3"])
  })

  it("returns ids absent from the response in missingIds, with no error", async () => {
    const { options } = setup([product("p1"), product("p3")])

    const result = await fetchCompareProducts(["p1", "p2", "p3"], options)

    expect(result.products.map((p) => p.id)).toEqual(["p1", "p3"])
    expect(result.missingIds).toEqual(["p2"])
  })

  it("rejects with the error when the request fails", async () => {
    const client = { list: jest.fn().mockRejectedValue(new Error("boom")) }

    await expect(
      fetchCompareProducts(["p1"], { regionId: "reg_1", client })
    ).rejects.toThrow("boom")
  })

  it("makes no request for an empty ids list", async () => {
    const { client, options } = setup([])

    const result = await fetchCompareProducts([], options)

    expect(client.list).not.toHaveBeenCalled()
    expect(result).toEqual({ products: [], missingIds: [] })
  })
})
```
