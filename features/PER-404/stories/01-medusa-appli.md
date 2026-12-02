# Story 01-medusa-appli: A comparison store that holds up to 4 products and persists them in browser storage

**Repo:** `medusa-appli`

## Context

`repo-tree/medusa-appli` has no `packages/storefront/` directory. This story creates the new private workspace package `packages/storefront/compare` and its framework-agnostic core. The core holds the selection (add, remove, clear, limit and duplicate rules) and mirrors it to `localStorage` under `medusa:compare`. Stories 2 and 3 build the React layer and the comparison page on top of it.

HLD rules that bind this story:
- The store holds product IDs and `addedAt` only, never product data.
- Only `core/storage.ts` touches `window.localStorage`.
- `core` never imports `react`.
- `add` results are `added`, `duplicate` and `limit_reached`. The duplicate check runs before the limit check, so a duplicate attempt never counts toward the limit.
- The limit is the constant `MAX_COMPARE_ITEMS = 4`. The storage key is `medusa:compare` and the schema version is `1`.
- Persistence is per browser: `localStorage` only, no server state.

## Acceptance Criteria

1. Given the comparison holds fewer than 4 products, when a product that is not selected is added, then it is added and keeps its insertion order. (AC2)
2. Given the comparison already holds 4 products, when a fifth product is added, then it is not added and the original 4 remain, and the result reports that the limit was reached. (AC2)
3. Given a product is already in the comparison, when it is added again, then the comparison does not change and the product appears only once, including when the comparison holds 4 products. A duplicate attempt does not count toward the limit. (AC3)
4. Given a product is removed, when the comparison is read, then the removed product is gone, the other products remain, and the removed product can be added again. Removing a product from a full comparison frees a slot. (AC6 behaviour at store level)
5. Given the comparison holds one or more products, when it is cleared, then no products remain. (AC7 behaviour at store level)
6. Given the customer has products in the comparison, when the customer reloads or returns on the same browser, then the same selection is restored. Given products were removed or the comparison was cleared, when the customer returns, then the removed products do not come back. (AC8)
7. Given the stored value is missing, unreadable or in an unknown format, when the comparison loads, then it starts empty without an error. Given it contains invalid entries, duplicates or more than 4 entries, then only valid, unique entries up to the first 4 are kept. (AC8 clarification)
8. Given browser storage is unavailable or fails, when products are added, removed or cleared, then the comparison keeps working for the current page session without showing an error. (AC8 clarification)

## Dependencies

`None`

## Out of Scope

- The Compare button and `useCompare` hook (Story 2).
- The comparison page, the user-facing remove and Clear All controls, and fetching product data (Story 3).
- Any change to `packages/medusa`, the admin dashboard or `www`.

## File Plan

Every path below is new except the root `package.json`. The paths are exactly those in the breakdown Scope for this story. No existing function changes, so there are no call sites to update.

### File: `package.json` (root, existing)

This file has no functions to change. It needs the workspace glob so the new package is installed and linked. The existing globs (`packages/*`, `packages/admin/*` and others) are one level deep and do not match `packages/storefront/compare`.

- In `workspaces.packages`, find the entry `"packages/design-system/*",`.
- Insert a new entry directly after it: `"packages/storefront/*",`.
- Leave the following entry `"packages/generated/*",` and every other entry unchanged.
- Make no other change to this file.

### File: `packages/storefront/compare/package.json` (new)

Private package manifest. There are no functions.

- `name`: `@medusajs/storefront-compare`. `private: true`. `version: "0.0.0"`.
- `dependencies`: `@medusajs/js-sdk` and `@medusajs/types`, both at `"2.23.0"`. This is the pinned form `packages/admin/dashboard/package.json` uses for `@medusajs/*` packages. Story 3 uses these two packages. They are declared here so the manifest is created once.
- `peerDependencies`: `react` `>=18`. Story 2's `useSyncExternalStore` needs React 18 or later, and the root installs React 19.
- `scripts.test`: `../../../node_modules/.bin/vitest --run`. This is the form `packages/admin/dashboard/package.json` uses. It sits at the same directory depth, and that package does not declare `vitest` locally.
- No `build` script and no `main`, `module` or `types` fields are added. The breakdown Scope lists no tsup config, and the package is private and consumed from source. If a build is needed later, mirror `packages/admin/admin-shared/package.json` (`build`: `yarn run -T tsup`, with its `tsup.config.cjs`).
- Do not add a `"type"` field. `packages/admin/admin-shared/package.json` has none, so the package is CommonJS and, under `Node16`, relative imports need no file extension. All relative imports in this package are written without an extension.

### File: `packages/storefront/compare/tsconfig.json` (new)

No functions.

- `extends`: `../../../_tsconfig.base.json`.
- `compilerOptions.lib`: `["ES2021", "DOM"]`. The base has no `DOM`, and `window` and `StorageEvent` need it.
- `compilerOptions.jsx`: `"react-jsx"`. The base sets no `jsx`, and Stories 2 and 3 add `.tsx` files.
- `include`: `["src"]`.
- `exclude`: `["dist", "node_modules", "src/**/*.spec.ts", "src/**/*.spec.tsx"]`.
- The base `rootDir` and `outDir` (`${configDir}/src`, `${configDir}/dist`) apply unchanged.

### File: `packages/storefront/compare/vitest.config.ts` (new)

No functions. Default export of `defineConfig` from `vitest/config`.

- `test.environment`: `"jsdom"`.
- `test.include`: `["src/**/*.spec.ts", "src/**/*.spec.tsx"]`.
- Do not enable `globals`. Specs import `describe`, `it`, `expect`, `vi`, `beforeEach` and `afterEach` from `vitest`.
- No setup files are needed. The specs use plain DOM assertions, and `window.localStorage` is provided by jsdom.

### File: `packages/storefront/compare/src/core/constants.ts` (new)

No functions. Exports three constants:

```ts
export const COMPARE_STORAGE_KEY = "medusa:compare"
export const MAX_COMPARE_ITEMS = 4
export const COMPARE_SCHEMA_VERSION = 1
```

### File: `packages/storefront/compare/src/core/types.ts` (new)

No functions. Exports:

```ts
export interface CompareItem {
  productId: string
  addedAt: number
}

export interface StoredCompare {
  version: number
  items: CompareItem[]
}

export type AddResult = "added" | "duplicate" | "limit_reached"
```

### File: `packages/storefront/compare/src/core/storage.ts` (new)

The only module that touches `window.localStorage`. It imports `COMPARE_STORAGE_KEY`, `COMPARE_SCHEMA_VERSION` and `MAX_COMPARE_ITEMS` from `./constants`, and `CompareItem` and `StoredCompare` from `./types`. Test coverage is in `storage.spec.ts` (Tests 7, 8 and 9).

#### Function: `isRecord`

Module-private helper: `(value: unknown): value is Record<string, unknown>`. It returns true when `value` is a non-null object and not an array.

#### Function: `readStored`

`readStored(): CompareItem[]`. It never throws and returns a fresh array on each call.

Algorithm, in order:
1. If `typeof window === "undefined"` (server rendering), return `[]`.
2. Read `raw = window.localStorage.getItem(COMPARE_STORAGE_KEY)` inside a `try/catch`. The access to `window.localStorage` is inside the `try`, because it can itself throw when storage is blocked. On a throw, return `[]`.
3. If `raw === null`, return `[]`.
4. Run `JSON.parse(raw)` inside a `try/catch`. On a throw, return `[]`.
5. If the parsed value is not a record, or its `version` is not `COMPARE_SCHEMA_VERSION`, or its `items` is not an array, return `[]`.
6. Walk `items` in order and build the result:
   - Skip an entry that is not a record, or whose `productId` is not a non-empty string.
   - Skip an entry whose `productId` was already seen, so the first occurrence is kept.
   - Push `{ productId, addedAt }`. `addedAt` is the entry's value when its `typeof` is `"number"`, otherwise `0`. This only keeps the type valid, because `addedAt` is diagnostic.
7. Return the result truncated to the first `MAX_COMPARE_ITEMS` entries. Truncation runs after the drop and dedupe steps, so invalid entries never use up slots.

#### Function: `writeStored`

`writeStored(items: ReadonlyArray<CompareItem>): void`.

- If `typeof window === "undefined"`, return.
- Build `const payload: StoredCompare = { version: COMPARE_SCHEMA_VERSION, items: [...items] }`.
- Inside a `try/catch`, call `window.localStorage.setItem(COMPARE_STORAGE_KEY, JSON.stringify(payload))`.
- Swallow any error (unavailable, quota or blocked storage). It does not log and does not rethrow. The in-memory state in the store stays valid.

### File: `packages/storefront/compare/src/core/compare-store.ts` (new)

It imports `readStored` and `writeStored` from `./storage`, `COMPARE_STORAGE_KEY` and `MAX_COMPARE_ITEMS` from `./constants`, and `AddResult` and `CompareItem` from `./types`. Test coverage is in `compare-store.spec.ts` (Tests 1 to 6 and 10).

It exports the `CompareStore` interface, the factory `createCompareStore`, and the shared instance `compareStore`:

```ts
export interface CompareStore {
  getItems(): ReadonlyArray<CompareItem>
  add(productId: string): AddResult
  remove(productId: string): void
  clear(): void
  has(productId: string): boolean
  subscribe(listener: () => void): () => void
}
```

Declare `createCompareStore` as a function declaration. Place `export const compareStore: CompareStore = createCompareStore()` at the end of the file, after it. `compareStore` is created when the module is imported, and it is the instance Stories 2 and 3 use. On the server `readStored` returns `[]`, so importing it during server rendering is safe.

#### Function: `createCompareStore`

`createCompareStore(): CompareStore`. Closure state: `items: ReadonlyArray<CompareItem>`, initialised once from `readStored()`, and a `Set<() => void>` of listeners. The returned methods are plain closures, so they can be passed around unbound (Story 2 relies on this).

Cross-cutting rules for all the methods below:
- **Immutability.** `items` is only ever replaced by a new array, never mutated. `getItems()` returns the current reference, which is stable between changes. Story 2's `useSyncExternalStore` requires this.
- **Commit helper.** An inner `commit(next)` sets `items = next`, calls `writeStored(next)`, then calls every listener. Every state-changing path uses it, so the order is always write, then notify.
- **In-memory fallback.** Nothing extra is needed. `writeStored` swallows failures, and `items` in the closure stays the source of truth for the page session. When storage cannot be read, `readStored` returns `[]` and the store starts empty.

#### Function: `getItems`

Returns the closure's current `items` reference, without copying.

#### Function: `add`

`add(productId: string): AddResult`
1. If an item with this `productId` exists, return `"duplicate"` with no commit. This check runs first, so a full comparison still reports `duplicate`.
2. Otherwise, if `items.length >= MAX_COMPARE_ITEMS`, return `"limit_reached"` with no commit.
3. Otherwise call `commit([...items, { productId, addedAt: Date.now() }])` and return `"added"`.

#### Function: `remove`

`remove(productId: string): void`. If no item matches, do nothing (no write, no notify). Otherwise `commit(items.filter((item) => item.productId !== productId))`.

#### Function: `clear`

`clear(): void`. If `items` is already empty, do nothing. Otherwise `commit([])`.

#### Function: `has`

`has(productId: string): boolean` returns `items.some((item) => item.productId === productId)`.

#### Function: `subscribe`

`subscribe(listener: () => void): () => void`
- Add the listener to the set.
- When the set goes from 0 to 1 listeners and `typeof window !== "undefined"`, call `window.addEventListener("storage", handleStorageEvent)`. `handleStorageEvent` is the single inner function defined once per store, so the same reference is used for removal.
- Return an unsubscribe function that deletes the listener. When the set becomes empty, it calls `window.removeEventListener("storage", handleStorageEvent)`.

#### Function: `handleStorageEvent`

Inner handler `(event: StorageEvent): void`, registered by `subscribe`.
- Ignore the event if `event.key !== null && event.key !== COMPARE_STORAGE_KEY`. A `null` key means the whole storage was cleared, so the store re-reads.
- Otherwise set `items = readStored()`, so the validation rules apply to data written by another tab, and then call every listener.
- It never calls `writeStored`, so two tabs cannot loop.

### File: `packages/storefront/compare/src/index.ts` (new)

No functions. This story owns the core exports. Stories 2 and 3 only append to the file.

```ts
export {
  COMPARE_STORAGE_KEY,
  MAX_COMPARE_ITEMS,
  COMPARE_SCHEMA_VERSION,
} from "./core/constants"
export type { CompareItem, StoredCompare, AddResult } from "./core/types"
export { createCompareStore, compareStore } from "./core/compare-store"
export type { CompareStore } from "./core/compare-store"
```

`readStored` and `writeStored` are internal and not exported.

### File: `packages/storefront/compare/src/core/compare-store.spec.ts` (new)

Test file, no production code. It covers 7 of the 10 tests:
- Test 1: add up to 4 products in order.
- Test 2: the refused fifth product.
- Test 3: duplicates, including when the store is full.
- Test 4: remove, slot freeing and re-add.
- Test 5: clear.
- Test 6: restore from `localStorage` in a new store instance.
- Test 10: the cross-tab `storage` event.

The code is under `## Tests`.

### File: `packages/storefront/compare/src/core/storage.spec.ts` (new)

Test file, no production code. It covers 3 of the 10 tests:
- Test 7: unreadable or unknown stored values give an empty list.
- Test 8: invalid entries, duplicates and over-long lists are normalised.
- Test 9: a throwing `localStorage` does not break the store.

The code is under `## Tests`.

## Interfaces (summary)

| Name | Signature | Owner file |
|------|-----------|------------|
| `COMPARE_STORAGE_KEY`, `MAX_COMPARE_ITEMS`, `COMPARE_SCHEMA_VERSION` | `"medusa:compare"`, `4`, `1` | `core/constants.ts` |
| `CompareItem`, `StoredCompare`, `AddResult` | as above | `core/types.ts` |
| `readStored` | `() => CompareItem[]` (internal) | `core/storage.ts` |
| `writeStored` | `(items: ReadonlyArray<CompareItem>) => void` (internal) | `core/storage.ts` |
| `CompareStore` | interface above | `core/compare-store.ts` |
| `createCompareStore` | `() => CompareStore` | `core/compare-store.ts` |
| `compareStore` | `CompareStore` (shared instance) | `core/compare-store.ts` |
| `CompareStore.add` | `(productId: string) => AddResult` | `core/compare-store.ts` |

Stored value in `localStorage["medusa:compare"]`: `{ "version": 1, "items": [{ "productId": "prod_01...", "addedAt": 1735689600000 }] }`.

## Tests

Ten tests, matching the breakdown Verification Approach (7 in `compare-store.spec.ts`, 3 in `storage.spec.ts`). All use `vitest` with the jsdom environment. Tests 7 and 8 each check several cases inside one `it`, so the count stays at ten.

### `packages/storefront/compare/src/core/compare-store.spec.ts`

```ts
import { beforeEach, describe, expect, it, vi } from "vitest"
import { COMPARE_STORAGE_KEY } from "./constants"
import { createCompareStore } from "./compare-store"

const ids = (store: ReturnType<typeof createCompareStore>) =>
  store.getItems().map((item) => item.productId)

describe("compare store", () => {
  beforeEach(() => {
    window.localStorage.clear()
  })

  // Test 1 (AC1 of this story)
  it("adds up to 4 new products and keeps insertion order", () => {
    const store = createCompareStore()

    expect(store.add("p1")).toBe("added")
    expect(store.add("p2")).toBe("added")
    expect(store.add("p3")).toBe("added")
    expect(store.add("p4")).toBe("added")

    expect(ids(store)).toEqual(["p1", "p2", "p3", "p4"])
  })

  // Test 2 (AC2 of this story)
  it("refuses a fifth product and leaves the 4 items unchanged", () => {
    const store = createCompareStore()
    ;["p1", "p2", "p3", "p4"].forEach((id) => store.add(id))

    expect(store.add("p5")).toBe("limit_reached")

    expect(ids(store)).toEqual(["p1", "p2", "p3", "p4"])
    expect(store.has("p5")).toBe(false)
  })

  // Test 3 (AC3 of this story)
  it("reports a duplicate and leaves state unchanged, including when full", () => {
    const store = createCompareStore()
    store.add("p1")

    expect(store.add("p1")).toBe("duplicate")
    expect(ids(store)).toEqual(["p1"])

    ;["p2", "p3", "p4"].forEach((id) => store.add(id))
    expect(store.getItems()).toHaveLength(4)

    expect(store.add("p2")).toBe("duplicate")
    expect(ids(store)).toEqual(["p1", "p2", "p3", "p4"])
  })

  // Test 4 (AC4 of this story)
  it("removes a product, frees a slot in a full store and allows re-adding", () => {
    const store = createCompareStore()
    ;["p1", "p2", "p3", "p4"].forEach((id) => store.add(id))

    store.remove("p2")
    expect(ids(store)).toEqual(["p1", "p3", "p4"])
    expect(store.has("p2")).toBe(false)

    expect(store.add("p5")).toBe("added")
    expect(ids(store)).toEqual(["p1", "p3", "p4", "p5"])

    store.remove("p5")
    expect(store.add("p2")).toBe("added")
    expect(ids(store)).toEqual(["p1", "p3", "p4", "p2"])

    store.remove("does-not-exist")
    expect(ids(store)).toEqual(["p1", "p3", "p4", "p2"])
  })

  // Test 5 (AC5 of this story)
  it("clears all products", () => {
    const store = createCompareStore()
    store.add("p1")
    store.add("p2")

    store.clear()

    expect(store.getItems()).toEqual([])
    expect(store.has("p1")).toBe(false)
  })

  // Test 6 (AC6 of this story)
  it("restores the selection in a new store instance after add, remove and clear", () => {
    const first = createCompareStore()
    first.add("p1")
    first.add("p2")
    first.add("p3")
    expect(ids(createCompareStore())).toEqual(["p1", "p2", "p3"])

    first.remove("p2")
    expect(ids(createCompareStore())).toEqual(["p1", "p3"])

    first.clear()
    expect(ids(createCompareStore())).toEqual([])

    const stored = JSON.parse(window.localStorage.getItem(COMPARE_STORAGE_KEY)!)
    expect(stored).toEqual({ version: 1, items: [] })
  })

  // Test 10 (AC6 of this story: a change made in another tab)
  it("refreshes items and notifies subscribers on a storage event for the compare key", () => {
    const store = createCompareStore()
    const listener = vi.fn()
    const unsubscribe = store.subscribe(listener)

    window.localStorage.setItem(
      COMPARE_STORAGE_KEY,
      JSON.stringify({
        version: 1,
        items: [{ productId: "x", addedAt: 1 }],
      })
    )
    window.dispatchEvent(
      new StorageEvent("storage", { key: COMPARE_STORAGE_KEY })
    )

    expect(ids(store)).toEqual(["x"])
    expect(listener).toHaveBeenCalledTimes(1)

    window.dispatchEvent(new StorageEvent("storage", { key: "other-key" }))
    expect(listener).toHaveBeenCalledTimes(1)

    unsubscribe()
    window.dispatchEvent(
      new StorageEvent("storage", { key: COMPARE_STORAGE_KEY })
    )
    expect(listener).toHaveBeenCalledTimes(1)
  })
})
```

### `packages/storefront/compare/src/core/storage.spec.ts`

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from "vitest"
import { COMPARE_STORAGE_KEY } from "./constants"
import { createCompareStore } from "./compare-store"
import { readStored } from "./storage"

describe("compare storage", () => {
  beforeEach(() => {
    window.localStorage.clear()
  })

  afterEach(() => {
    vi.restoreAllMocks()
  })

  // Test 7 (AC7 of this story)
  it("returns an empty list for a missing key, invalid JSON and an unknown version", () => {
    expect(readStored()).toEqual([])

    window.localStorage.setItem(COMPARE_STORAGE_KEY, "{not json")
    expect(() => readStored()).not.toThrow()
    expect(readStored()).toEqual([])

    window.localStorage.setItem(
      COMPARE_STORAGE_KEY,
      JSON.stringify({ version: 2, items: [{ productId: "a", addedAt: 1 }] })
    )
    expect(readStored()).toEqual([])

    window.localStorage.setItem(COMPARE_STORAGE_KEY, JSON.stringify([1, 2]))
    expect(readStored()).toEqual([])

    window.localStorage.setItem(
      COMPARE_STORAGE_KEY,
      JSON.stringify({ version: 1, items: "nope" })
    )
    expect(readStored()).toEqual([])
  })

  // Test 8 (AC7 of this story)
  it("drops invalid entries, removes duplicates keeping the first and truncates to 4", () => {
    window.localStorage.setItem(
      COMPARE_STORAGE_KEY,
      JSON.stringify({
        version: 1,
        items: [
          { productId: "a", addedAt: 1 },
          { addedAt: 2 },
          { productId: "", addedAt: 3 },
          { productId: 5, addedAt: 4 },
          { productId: "a", addedAt: 5 },
          { productId: "b", addedAt: 6 },
          { productId: "c", addedAt: 7 },
          { productId: "d", addedAt: 8 },
          { productId: "e", addedAt: 9 },
        ],
      })
    )

    const items = readStored()

    expect(items.map((item) => item.productId)).toEqual(["a", "b", "c", "d"])
    expect(items[0].addedAt).toBe(1)
  })

  // Test 9 (AC8 of this story)
  it("keeps working in memory without raising an error when localStorage throws", () => {
    vi.spyOn(Storage.prototype, "getItem").mockImplementation(() => {
      throw new Error("storage blocked")
    })
    vi.spyOn(Storage.prototype, "setItem").mockImplementation(() => {
      throw new Error("quota exceeded")
    })

    let store!: ReturnType<typeof createCompareStore>
    expect(() => {
      store = createCompareStore()
    }).not.toThrow()

    expect(() => store.add("p1")).not.toThrow()
    expect(store.add("p2")).toBe("added")
    expect(store.getItems().map((item) => item.productId)).toEqual(["p1", "p2"])

    expect(() => store.remove("p1")).not.toThrow()
    expect(store.getItems().map((item) => item.productId)).toEqual(["p2"])

    expect(() => store.clear()).not.toThrow()
    expect(store.getItems()).toEqual([])
  })
})
```

## Verify before building

- After the root `package.json` change, run `yarn install` so the new workspace is linked. Then run `yarn workspace @medusajs/storefront-compare test` to run the 10 specs. `repo-context/medusa-appli.md` lists no test or lint command, so record the exact commands that work.
- Compare the new package's `package.json` and `tsconfig.json` with `packages/admin/admin-shared` for the `Node16` extensionless-import rule (no `"type"` field), and with `packages/admin/dashboard` for the vitest `test` script form and vitest config (including the jsdom environment). Adjust only if they differ from what is written above (verify in `packages/admin/dashboard`).
- `vi.spyOn(Storage.prototype, ...)` in Test 9 assumes jsdom exposes `localStorage` through `Storage.prototype`. If it does not, mock `window.localStorage` with `Object.defineProperty` instead. The expected behaviour stays the same.
