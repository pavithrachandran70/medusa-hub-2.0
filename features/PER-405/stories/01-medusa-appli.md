# Story 01-medusa-appli: Compare list persists in the browser and can be shared with components

**Repo:** `medusa-appli` (base branch `develop`)

## Context

Every other part of the comparison feature reads or changes the list of products selected for comparison. This story builds that list as UI-free logic with the limit of 4, the duplicate rule and browser storage. It also adds a small hook that components use. It makes no backend change.

**Path caveat.** `repo-tree/medusa-appli` and `repo-context/medusa-appli.md` show no storefront application. The paths below follow the HLD and breakdown: they sit under `storefront/` and are all new. If a storefront exists in `medusa-appli` outside the visible tree, keep the same sub-paths under its real root. Check this with a search for the product card component before writing the hook.

Existing files this story reads but does not change:
- `package.json` (root): read the real test and lint commands from here. `repo-context` leaves them empty.
- `define_jest_config.js` and `jest.config.js` (root): show the repo uses jest with `@swc/jest` for `.ts`. Verify how the storefront runs its tests.

## Acceptance Criteria

1. Given the comparison list holds fewer than 4 products, when a product not yet in the list is added, then it is added and the list grows by one. (AC2)
2. Given the comparison list holds exactly 4 products, when a fifth, different product is added, then it is not added, the list still holds the original 4 products, and the result reports that the limit was reached. (AC2)
3. Given a product is already in the list, when it is added again, then the list is unchanged and the product appears only once. (AC3)
4. Given the list holds 4 products, when one of them is added again, then the list is unchanged and the product is not treated as a fifth product. (AC3)
5. Given a product is removed, then it leaves the list and the other products remain. Given the list is cleared, then it becomes empty. (AC6, AC7)
6. Given a product was removed, when it is added again, then it can be added, subject to the limit of 4. (AC6)
7. Given the list holds products, when the page is reloaded or the storefront is reopened in the same browser, then the list contains the same products in the same order. (AC8)
8. Given a product was removed or the list was cleared, when the customer returns later in the same browser, then the list reflects that and does not bring the products back. (AC8)
9. Given a different browser or device with empty storage, then the list starts empty. (AC8)

## File plan

### `storefront/src/lib/compare/constants.ts` (new)

Holds two exported constants:
- `COMPARE_LIMIT = 4`
- `COMPARE_STORAGE_KEY = "medusa_compare_products"`

There are no functions. Both values have this one home, and no other file repeats the literals.

### `storefront/src/lib/compare/compare-store.ts` (new)

Pure logic with no UI imports. It imports only the two constants.

#### Function: `createCompareStore`

Signature: `createCompareStore(options?: CompareStoreOptions): CompareStore`. The types are in Interfaces below.

Resolve the dependencies:
- `options.storage` is `undefined`: use `getDefaultStorage()`.
- `options.storage` is `null`: memory only.
- `options.eventTarget` is `undefined`: use `window` if it exists, else none.
- `options.eventTarget` is `null`: no listener.

Keep these in the closure:
- `ids`: a frozen `string[]`, replaced on every change and never mutated. It starts as the result of `loadIds()`.
- `listeners`: a `Set<() => void>`.

Methods:
- `getIds()`: returns the current frozen `ids`. The same reference is returned until the list changes. `useSyncExternalStore` in the hook depends on this.
- `has(id)`: `ids.includes(id)`.
- `add(id)`: see the algorithm notes.
- `remove(id)` and `clear()`: see the algorithm notes.
- `subscribe(listener)`: add to `listeners` and return a function that deletes it.

At creation, if an event target exists, register a `storage` listener (see Function: `onStorageEvent`).

#### Function: `loadIds` (internal, not exported)

Signature: `loadIds(storage: StorageLike | null): readonly string[]`.
- No storage: return the empty list.
- Read `storage.getItem(COMPARE_STORAGE_KEY)` inside try/catch. A throw returns the empty list.
- Pass a non-null raw string to `parseStoredIds(raw)`. A null raw returns the empty list.

#### Function: `parseStoredIds` (internal, not exported)

Signature: `parseStoredIds(raw: string): readonly string[]`.
- Call `JSON.parse` inside try/catch. Invalid JSON returns the empty list.
- The parsed value must be a non-null object with `version === 1` and `Array.isArray(ids)` where every element is a `string`. Otherwise return the empty list.
- Otherwise remove duplicates, keeping the first occurrence of each id and its order. Then keep the first `COMPARE_LIMIT` ids. Dedupe first, then cut.

#### Function: `getDefaultStorage` (internal, not exported)

Signature: `getDefaultStorage(): StorageLike | null`.
- Return `null` if `typeof window === "undefined"`. This is the server-side case, so the list is empty there.
- Otherwise return `window.localStorage` inside try/catch. Browsers can throw a `SecurityError` on access, and a throw returns `null`.

#### Function: `onStorageEvent` (internal closure inside `createCompareStore`)

Signature: `(event: { key: string | null }) => void`.
- Ignore the event unless `event.key === COMPARE_STORAGE_KEY` or `event.key === null`. A null key means the whole storage was cleared.
- Set `next = loadIds(storage)`. If `next` has the same ids in the same order as `ids`, do nothing. Otherwise replace `ids` with `next` and notify subscribers. This path does not write to storage.

#### Function: `add`

Signature: `add(productId: string): AddResult`. It follows HLD ADR-3.
- Step 1: if `ids.includes(productId)`, return `"duplicate"`. Nothing is written or notified.
- Step 2: else if `ids.length >= COMPARE_LIMIT`, return `"limit_reached"`. Nothing is written or notified.
- Step 3: else call `commit([...ids, productId])` and return `"added"`.

#### Function: `remove`

Signature: `remove(productId: string): void`.
- If the id is not in `ids`, return and change nothing.
- Otherwise call `commit(ids.filter((id) => id !== productId))`.

#### Function: `clear`

Signature: `clear(): void`.
- If `ids` is already empty, return and change nothing.
- Otherwise call `commit([])`. This writes `{"version":1,"ids":[]}`, so cleared products do not return after a reload.

#### Function: `commit` (internal closure inside `createCompareStore`)

Signature: `commit(next: string[]): void`.
1. Set `ids = Object.freeze(next)`.
2. Call `persist()`.
3. Call every listener from a copy of the `listeners` set, so a listener that unsubscribes does not disturb the loop.

#### Function: `persist` (internal closure inside `createCompareStore`)

Signature: `persist(): void`.
- If storage is `null`, return. The list stays in memory.
- Otherwise call `storage.setItem(COMPARE_STORAGE_KEY, JSON.stringify({ version: 1, ids }))` inside try/catch.
- A throw (full, blocked or private mode) is swallowed. The list stays in memory for the page session and nothing throws.

#### Shared instance

At the end of the file: `export const compareStore: CompareStore = createCompareStore()`.
- On the server it has no storage, so it is empty and does not touch `window`.
- In the browser it reads `localStorage` once at module load.

### `storefront/src/lib/compare/use-compare.tsx` (new)

Assumes React, as `packages/admin/dashboard` uses `.tsx`. Verify the storefront UI framework before writing it. If it is not React, port the hook and keep the same returned shape. The file contains no JSX.

#### Function: `useCompare`

Signature: `useCompare(store: CompareStore = compareStore): UseCompareResult`.
- Read the list with `useSyncExternalStore(store.subscribe, store.getIds, getServerIds)`.
- `getServerIds` returns a module-level frozen empty array and is used for the server snapshot and the first client render.
  - Server markup and first client markup are therefore both empty, so there is no hydration mismatch.
  - After hydration the real list appears. A button may flicker once from "not added" to "added" (HLD Risk 6).
- Return `{ ids, has, add, remove, clear }`.
  - `has` is `(id) => ids.includes(id)` wrapped in `useCallback` on `[ids]`, so components re-render with the list.
  - `add`, `remove` and `clear` are the store's methods, passed through without wrapping. The store owns all the logic.

#### Function: `getServerIds` (internal, not exported)

Signature: `getServerIds(): readonly string[]`. Returns the shared frozen empty array.

### `storefront/src/lib/compare/__tests__/compare-store.spec.ts` (new)

Covers the 14 tests listed in the breakdown. Test code is under `## Tests`.
- It builds each store with `createCompareStore({ storage: fakeStorage, eventTarget: fakeEventTarget })`, so no browser or jsdom is needed.
- A fake storage and a fake event target are defined at the top of the file.
- The store logic and the storage contract are covered here. The hook is not tested separately, because Stories 3 and 4 exercise it.

### Not touched

- `packages/medusa`, `packages/modules/*`, `packages/core/*`, `integration-tests/*`: no backend change.
- Root `package.json`, `jest.config.js`, `define_jest_config.js`: not changed. If the storefront needs its own test config, that is a storefront setup question. Verify it and raise it before the dev starts, and do not guess it here.
- The product card, the detail page and the comparison page: Stories 3 and 4.

## Interfaces

```ts
// constants.ts
export const COMPARE_LIMIT = 4
export const COMPARE_STORAGE_KEY = "medusa_compare_products"

// compare-store.ts
export type CompareState = {
  version: 1
  ids: string[] // product ids, insertion order, no duplicates, length <= 4
}

export type AddResult = "added" | "duplicate" | "limit_reached"

export interface CompareStore {
  getIds(): string[]
  has(productId: string): boolean
  add(productId: string): AddResult
  remove(productId: string): void
  clear(): void
  subscribe(listener: () => void): () => void
}

export type StorageLike = Pick<Storage, "getItem" | "setItem">

export type StorageChangeListener = (event: { key: string | null }) => void

export type StorageEventTargetLike = {
  addEventListener(type: "storage", listener: StorageChangeListener): void
  removeEventListener(type: "storage", listener: StorageChangeListener): void
}

export type CompareStoreOptions = {
  storage?: StorageLike | null // undefined: browser localStorage if any; null: memory only
  eventTarget?: StorageEventTargetLike | null // undefined: window if any; null: none
}

export function createCompareStore(options?: CompareStoreOptions): CompareStore
export const compareStore: CompareStore

// use-compare.tsx
export type UseCompareResult = {
  ids: readonly string[]
  has: (productId: string) => boolean
  add: (productId: string) => AddResult
  remove: (productId: string) => void
  clear: () => void
}

export function useCompare(store?: CompareStore): UseCompareResult
```

`getIds()` returns a frozen array typed as `string[]` to keep the HLD contract. Callers must not mutate it.

## Algorithm notes

- **Order of checks in `add`:** duplicate, then limit, then append. This makes AC3 hold at 4 products (ADR-3).
- **Storage format:** the value is `JSON.stringify({ version: 1, ids })`. For example, `{"version":1,"ids":["prod_1","prod_2"]}`.
- **Writes happen only on a real change:** a `duplicate`, a `limit_reached`, a `remove` of an absent id and a `clear` of an empty list write nothing and notify nobody.
- **Load happens at creation, on the client only:**
  - Without `window` or storage the list is empty.
  - Invalid input (bad JSON, `version` not 1, `ids` not an array of strings) gives an empty list and does not throw.
  - Valid input is deduplicated, then cut to the first 4.
  - Load never writes back. The next real change overwrites the bad value.
- **Other tabs:** the `storage` event reloads through `loadIds`, replaces the list only if it changed, and notifies subscribers.
- **AC8 coverage:** removal and clear persist because they write on every change. A new store on the same storage therefore sees the same list, not the old one. A new browser has empty storage, so the list starts empty.
- **Unavailable storage:** there are two cases, a null storage and a throwing write. In both, the list works in memory. AC8 does not hold across reloads then (HLD Risk 5).

## Tests

The file is `storefront/src/lib/compare/__tests__/compare-store.spec.ts`. It has 14 tests, matching the breakdown Verification Approach count. It uses jest globals (`describe`, `it`, `expect`), as the root `jest.config.js` does. Verify the storefront runner. Only the import line would change if it were vitest.

Mapping of tests to this story's acceptance criteria (and the ticket ACs they cover):

| # | Test | Story AC | Ticket AC |
|---|---|---|---|
| 1 | Adds a new id, appends it, writes the storage key | 1 | AC2 |
| 2 | Fifth, different id returns `limit_reached`, list stays at 4 | 2 | AC2 |
| 3 | Repeated id with fewer than 4 returns `duplicate`, unchanged | 3 | AC3 |
| 4 | Repeated id at 4 returns `duplicate`, not `limit_reached` | 4 | AC3 |
| 5 | `remove` deletes only that id and persists; absent id changes nothing; removed id can be added again | 5, 6 | AC6 |
| 6 | `clear` empties the list and writes an empty `ids` list | 5 | AC7 |
| 7 | New store on the same storage loads the same ids in the same order (reload keeps the selection) | 7 | AC8 |
| 8 | New store after `remove` or `clear` does not bring products back | 8 | AC8 |
| 9 | New store on empty storage starts empty | 9 | AC8 |
| 10 | Invalid stored data resets to empty without throwing | 7 (storage contract) | AC8 |
| 11 | Duplicates removed and list cut to the first 4 on load | 7 (storage contract) | AC8 |
| 12 | Throwing storage write keeps the list in memory, no throw | 7 (storage contract) | AC8 |
| 13 | `storage` event for the key reloads the list and notifies | 7 (storage contract) | AC8 |
| 14 | `subscribe` listener is called on change, not after unsubscribing | hook support | AC2, AC6, AC7 |

```ts
import { COMPARE_LIMIT, COMPARE_STORAGE_KEY } from "../constants"
import {
  createCompareStore,
  type StorageChangeListener,
} from "../compare-store"

const createFakeStorage = (initial: Record<string, string> = {}) => {
  const data = new Map<string, string>(Object.entries(initial))
  const writes: string[] = []
  return {
    data,
    writes,
    getItem: (key: string) => (data.has(key) ? (data.get(key) as string) : null),
    setItem: (key: string, value: string) => {
      writes.push(value)
      data.set(key, value)
    },
  }
}

const createFakeEventTarget = () => {
  const listeners = new Set<StorageChangeListener>()
  return {
    addEventListener: (_type: "storage", listener: StorageChangeListener) => {
      listeners.add(listener)
    },
    removeEventListener: (
      _type: "storage",
      listener: StorageChangeListener
    ) => {
      listeners.delete(listener)
    },
    emit: (key: string | null) => listeners.forEach((l) => l({ key })),
  }
}

const setup = (initial: Record<string, string> = {}) => {
  const storage = createFakeStorage(initial)
  const eventTarget = createFakeEventTarget()
  const store = createCompareStore({ storage, eventTarget })
  return { storage, eventTarget, store }
}

const fill = (store: ReturnType<typeof createCompareStore>, ids: string[]) =>
  ids.forEach((id) => store.add(id))

describe("compare store", () => {
  it("adds a new id, appends it and writes the storage key", () => {
    const { store, storage } = setup()

    expect(store.add("prod_1")).toBe("added")
    expect(store.getIds()).toEqual(["prod_1"])
    expect(store.has("prod_1")).toBe(true)
    expect(storage.data.get(COMPARE_STORAGE_KEY)).toBe(
      JSON.stringify({ version: 1, ids: ["prod_1"] })
    )

    expect(store.add("prod_2")).toBe("added")
    expect(store.getIds()).toEqual(["prod_1", "prod_2"])
  })

  it("refuses a fifth, different id with limit_reached", () => {
    const { store } = setup()
    fill(store, ["a", "b", "c", "d"])

    expect(store.add("e")).toBe("limit_reached")
    expect(store.getIds()).toEqual(["a", "b", "c", "d"])
    expect(store.getIds()).toHaveLength(COMPARE_LIMIT)
  })

  it("returns duplicate for an id already present when fewer than 4 are listed", () => {
    const { store, storage } = setup()
    fill(store, ["a", "b"])
    const writesBefore = storage.writes.length

    expect(store.add("a")).toBe("duplicate")
    expect(store.getIds()).toEqual(["a", "b"])
    expect(storage.writes.length).toBe(writesBefore)
  })

  it("returns duplicate, not limit_reached, for an id already present at 4", () => {
    const { store } = setup()
    fill(store, ["a", "b", "c", "d"])

    expect(store.add("c")).toBe("duplicate")
    expect(store.getIds()).toEqual(["a", "b", "c", "d"])
  })

  it("removes only the given id and persists; removing an absent id changes nothing", () => {
    const { store, storage } = setup()
    fill(store, ["a", "b", "c"])

    store.remove("b")
    expect(store.getIds()).toEqual(["a", "c"])
    expect(storage.data.get(COMPARE_STORAGE_KEY)).toBe(
      JSON.stringify({ version: 1, ids: ["a", "c"] })
    )

    const writesBefore = storage.writes.length
    store.remove("zzz")
    expect(store.getIds()).toEqual(["a", "c"])
    expect(storage.writes.length).toBe(writesBefore)

    // a removed product can be added again
    expect(store.add("b")).toBe("added")
    expect(store.getIds()).toEqual(["a", "c", "b"])
  })

  it("clears the list and writes an empty ids list", () => {
    const { store, storage } = setup()
    fill(store, ["a", "b"])

    store.clear()
    expect(store.getIds()).toEqual([])
    expect(storage.data.get(COMPARE_STORAGE_KEY)).toBe(
      JSON.stringify({ version: 1, ids: [] })
    )
  })

  it("loads the same ids in the same order in a new store on the same storage", () => {
    const storage = createFakeStorage()
    const first = createCompareStore({ storage, eventTarget: null })
    fill(first, ["p2", "p1", "p3"])

    const second = createCompareStore({ storage, eventTarget: null })
    expect(second.getIds()).toEqual(["p2", "p1", "p3"])
  })

  it("does not bring products back after remove or clear", () => {
    const storage = createFakeStorage()
    const first = createCompareStore({ storage, eventTarget: null })
    fill(first, ["a", "b", "c"])

    first.remove("b")
    expect(
      createCompareStore({ storage, eventTarget: null }).getIds()
    ).toEqual(["a", "c"])

    first.clear()
    expect(
      createCompareStore({ storage, eventTarget: null }).getIds()
    ).toEqual([])
  })

  it("starts with an empty list on empty storage", () => {
    const { store } = setup()
    expect(store.getIds()).toEqual([])
    expect(store.has("a")).toBe(false)
  })

  it("resets to empty without throwing on invalid stored data", () => {
    const invalid = [
      "{not json",
      JSON.stringify({ version: 2, ids: ["a"] }),
      JSON.stringify({ version: 1, ids: "a" }),
      JSON.stringify({ version: 1, ids: ["a", 1] }),
    ]

    invalid.forEach((raw) => {
      expect(() => {
        const { store } = setup({ [COMPARE_STORAGE_KEY]: raw })
        expect(store.getIds()).toEqual([])
      }).not.toThrow()
    })
  })

  it("removes duplicates on load and keeps the first 4", () => {
    const { store } = setup({
      [COMPARE_STORAGE_KEY]: JSON.stringify({
        version: 1,
        ids: ["a", "b", "a", "c", "d", "e"],
      }),
    })

    expect(store.getIds()).toEqual(["a", "b", "c", "d"])
  })

  it("keeps the list in memory and does not throw when storage writes throw", () => {
    const storage = {
      getItem: () => null,
      setItem: () => {
        throw new Error("QuotaExceededError")
      },
    }
    const store = createCompareStore({ storage, eventTarget: null })

    expect(() => store.add("a")).not.toThrow()
    expect(store.getIds()).toEqual(["a"])
    expect(() => store.clear()).not.toThrow()
    expect(store.getIds()).toEqual([])
  })

  it("reloads the list and notifies subscribers on a storage event for the key", () => {
    const { store, storage, eventTarget } = setup()
    let calls = 0
    store.subscribe(() => {
      calls += 1
    })

    storage.data.set(
      COMPARE_STORAGE_KEY,
      JSON.stringify({ version: 1, ids: ["x", "y"] })
    )

    eventTarget.emit("some_other_key")
    expect(store.getIds()).toEqual([])
    expect(calls).toBe(0)

    eventTarget.emit(COMPARE_STORAGE_KEY)
    expect(store.getIds()).toEqual(["x", "y"])
    expect(calls).toBe(1)
  })

  it("calls a subscribed listener on change and not after unsubscribing", () => {
    const { store } = setup()
    let calls = 0
    const unsubscribe = store.subscribe(() => {
      calls += 1
    })

    store.add("a")
    expect(calls).toBe(1)

    unsubscribe()
    store.add("b")
    expect(calls).toBe(1)
  })
})
```
