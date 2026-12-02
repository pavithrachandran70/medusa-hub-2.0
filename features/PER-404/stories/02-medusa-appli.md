# Story 02-medusa-appli: A Compare button for product cards and detail pages, backed by a `useCompare` hook

**Repo:** `medusa-appli`

## Context

Story 1 creates the private workspace package `packages/storefront/compare` with its framework-agnostic core. That core provides:

- the shared `compareStore` instance
- the `CompareStore` interface
- `AddResult`, `CompareItem` and `MAX_COMPARE_ITEMS`

This story adds the React layer over that store:

- a `useCompare` hook
- a `CompareButton` component

One `CompareButton` serves both product cards and product detail pages. It shows the selected state and the limit message. The repo has no storefront, so mounting the button into real card and detail pages is the host's job (see the breakdown open questions).

HLD rules that bind this story:

- Only the `react` layer imports `react`. Nothing under `src/core/` changes.
- The store holds product IDs only. The hook never holds product data.
- `add` results are `added`, `duplicate` and `limit_reached`.
- A selected product shows "In comparison" with `aria-pressed="true"`. Clicking it does not toggle it off.
- A refusal at the 4-product limit is never silent.
- A duplicate attempt produces no change and no error.
- Persistence is per browser (`localStorage` key `medusa:compare`) and is owned by Story 1.

## Acceptance Criteria

1. Given a product card or a product detail page in a storefront, when it shows the `CompareButton` for that product, then the card or page displays a Compare button. The same component serves both. (AC1)
2. Given the comparison holds fewer than 4 products, when the customer clicks Compare on a product that is not selected, then it is added and the button shows that it is in the comparison. (AC2)
3. Given the comparison already holds 4 products, when the customer clicks Compare on a fifth product, then it is not added, the original 4 remain, and the customer is told the limit has been reached. (AC2)
4. Given a product is already in the comparison, when the customer clicks Compare on it again, from a card or a detail page, then the comparison does not change and the product appears only once. (AC3)
5. Given the comparison was restored from browser storage, when the Compare button for a selected product is displayed, then it shows the selected state. (AC8)

## Dependencies

- Story 1. It provides `compareStore`, the `CompareStore` interface, `AddResult`, `CompareItem`, `MAX_COMPARE_ITEMS`, persistence, `src/index.ts`, the package `tsconfig.json` and `vitest.config.ts`.

## Out of Scope

- The store, persistence and storage schema (Story 1).
- The comparison page, the remove and Clear All controls, and product data fetching (Story 3). Story 3 reuses `useCompare`.
- Mounting `CompareButton` into a real storefront's cards and pages.
- Any change to `packages/medusa`, the admin dashboard or `www`.

## File Plan

`repo-tree/medusa-appli` has no `packages/storefront/` directory yet, because Story 1 creates it. The paths below are exactly the Scope paths from the breakdown for this story. All are new except `src/index.ts`, which Story 1 creates and this story only appends to.

No existing function changes signature or behaviour, so no call sites need updating. Story 3's `ComparePage` is the only later consumer of `useCompare`, and it uses the hook as defined here.

### File: `packages/storefront/compare/src/react/use-compare.ts` (new)

This file imports:

- `useSyncExternalStore` from `react`
- `compareStore` from `../core/compare-store`
- the types `AddResult` and `CompareItem` from `../core/types`

Relative imports are written without a file extension, matching the convention Story 1 settled on (see "Verify before building").

Module-level constant, used as a stable server snapshot:

```ts
const EMPTY_ITEMS: ReadonlyArray<CompareItem> = []
```

Exported type:

```ts
export interface UseCompareResult {
  items: ReadonlyArray<CompareItem>
  add(productId: string): AddResult
  remove(productId: string): void
  clear(): void
  has(productId: string): boolean
}
```

#### Function: `useCompare`

`useCompare(): UseCompareResult`

Algorithm:

1. Call `useSyncExternalStore(compareStore.subscribe, compareStore.getItems, () => EMPTY_ITEMS)` and keep the result as `items`.
   - `subscribe` and `getItems` are closure-based methods on the object `createCompareStore` returns (Story 1), so passing them unbound is safe. Both references are stable.
   - Story 1 guarantees that `getItems()` returns the same array reference until state changes. `useSyncExternalStore` requires this, and without it React would loop.
   - The server snapshot is `EMPTY_ITEMS`, which agrees with `readStored` returning `[]` on the server.
2. Build `has` from the snapshot, not from `compareStore.has`: `(productId) => items.some((item) => item.productId === productId)`. A consumer then reads a value consistent with the `items` it received in the same render.
3. Return `{ items, add: compareStore.add, remove: compareStore.remove, clear: compareStore.clear, has }`.
   - `add` returns the `AddResult` unchanged.
   - There is no local state and no effect. The duplicate, limit and persistence rules stay in Story 1.

### File: `packages/storefront/compare/src/react/compare-button.tsx` (new)

This file imports:

- `useState` and the type `ReactElement` from `react`
- `useCompare` from `./use-compare`
- `MAX_COMPARE_ITEMS` from `../core/constants`
- the type `CompareItem` from `../core/types`

It relies on `jsx: "react-jsx"` from the package `tsconfig.json` (Story 1), so it needs no `React` import.

Exported type:

```ts
export interface CompareButtonProps {
  productId: string
}
```

#### Function: `CompareButton`

`CompareButton({ productId }: CompareButtonProps): ReactElement`

State and derived values:

- `const { items, add, has } = useCompare()`.
- `const selected = has(productId)`.
- `const [refusedAt, setRefusedAt] = useState<ReadonlyArray<CompareItem> | null>(null)`. It remembers the `items` snapshot that was current when the last click was refused for the limit.
- `const showLimitMessage = refusedAt === items && !selected`.
  - The store returns the same `items` reference until state changes (Story 1). The message therefore stays visible while the comparison is unchanged.
  - It disappears on its own when any change happens (a slot is freed, or this product becomes selected). It does not reappear later without a new click.
  - It is derived during render, so no effect is needed.
  - Each button instance holds its own `refusedAt`, so a refusal is shown only next to the button that was clicked.

Rendered output is a fragment with two siblings:

- `<button type="button" aria-pressed={selected} onClick={handleClick}>`
  - The label is `"In comparison"` when `selected`, otherwise `"Compare"`.
  - It is not `disabled` when selected, so assistive technology keeps reading its state, and the click is a harmless no-op.
  - React renders the boolean `aria-pressed` as the string `"true"` or `"false"`.
- `<span role="status">`, always mounted
  - It contains the limit message only when `showLimitMessage` is true, and is otherwise empty.
  - The text is `` `You can compare up to ${MAX_COMPARE_ITEMS} products. Remove one to add another.` ``. The wording is an implementation detail.
  - A live region that stays mounted lets screen readers announce the message when it appears.

The component takes only `productId`. There is no `className` prop in this story, and styling comes from the host.

#### Function: `handleClick`

Inner function of `CompareButton`, passed to the button's `onClick`.

1. `const result = add(productId)`.
2. `setRefusedAt(result === "limit_reached" ? items : null)`. On a refusal the store is unchanged, so `items` is the current snapshot.
3. Nothing else:
   - For `"added"`, the store notifies and the button re-renders as selected.
   - For `"duplicate"`, the store is unchanged, so nothing is shown and no error occurs.
   - A click on an already selected button calls `add`, gets `duplicate`, and changes nothing. There is no toggle-off.

### File: `packages/storefront/compare/src/index.ts` (existing, created by Story 1)

Story 1 owns the core exports in this file, and this story leaves them untouched. There is no function to change. After the last existing export, the line `export type { CompareStore } from "./core/compare-store"`, append:

```ts
export { useCompare } from "./react/use-compare"
export type { UseCompareResult } from "./react/use-compare"
export { CompareButton } from "./react/compare-button"
export type { CompareButtonProps } from "./react/compare-button"
```

Story 3 later appends its own exports after these lines.

### File: `packages/storefront/compare/src/react/compare-button.spec.tsx` (new)

This file contains the 5 tests from the breakdown Verification Approach and no production code. The test code is under `## Tests`. It covers:

1. An unselected product switches to the selected state on click (AC1, AC2).
2. A repeat click on a selected product leaves the selection unchanged (AC4).
3. The limit message shows with 4 products selected and the original 4 remain (AC3).
4. Two `CompareButton` instances share one store (AC1, AC2, AC4).
5. A selection restored from `localStorage` shows the selected state (AC5).

## Interfaces (summary)

| Name | Signature | Owner file |
|------|-----------|------------|
| `useCompare` | `() => UseCompareResult` | `react/use-compare.ts` |
| `UseCompareResult` | `{ items: ReadonlyArray<CompareItem>; add(productId: string): AddResult; remove(productId: string): void; clear(): void; has(productId: string): boolean }` | `react/use-compare.ts` |
| `CompareButton` | `(props: { productId: string }) => ReactElement` | `react/compare-button.tsx` |
| `CompareButtonProps` | `{ productId: string }` | `react/compare-button.tsx` |

Consumed from Story 1 and unchanged: `compareStore: CompareStore`, `AddResult`, `CompareItem`, `MAX_COMPARE_ITEMS`. Storage is as Story 1 defines it: `localStorage["medusa:compare"]` holds `{ "version": 1, "items": [{ "productId": "...", "addedAt": 0 }] }`.

## Tests

There are 5 tests, matching the breakdown Verification Approach, all in one file.

Setup notes:

- `compareStore` is a shared instance created when its module is first imported. `beforeEach` therefore calls `vi.resetModules()`, and each test loads `./compare-button` and `../core/compare-store` with a dynamic import. Each test gets a fresh store that reads whatever `localStorage` holds at that moment, and Test 5 relies on this.
- Vitest globals are off (Story 1 config), so the spec calls `cleanup()` itself in `afterEach`.
- The spec uses `createElement` instead of JSX, because the package `tsconfig.json` excludes spec files.
- Assertions use plain DOM properties, so no jest-dom setup file is needed.

### `packages/storefront/compare/src/react/compare-button.spec.tsx`

```tsx
import { createElement, Fragment } from "react"
import { cleanup, render, screen } from "@testing-library/react"
import userEvent from "@testing-library/user-event"
import { afterEach, beforeEach, describe, expect, it, vi } from "vitest"

const STORAGE_KEY = "medusa:compare"

async function load() {
  const { CompareButton } = await import("./compare-button")
  const { compareStore } = await import("../core/compare-store")
  return { CompareButton, compareStore }
}

const ids = (store: { getItems(): ReadonlyArray<{ productId: string }> }) =>
  store.getItems().map((item) => item.productId)

describe("CompareButton", () => {
  beforeEach(() => {
    window.localStorage.clear()
    vi.resetModules()
  })

  afterEach(() => {
    cleanup()
  })

  // Test 1 (AC1, AC2 of this story)
  it("renders Compare for an unselected product and switches to In comparison on click", async () => {
    const { CompareButton, compareStore } = await load()
    const user = userEvent.setup()

    render(createElement(CompareButton, { productId: "p1" }))

    const before = screen.getByRole("button", { name: "Compare" })
    expect(before.getAttribute("aria-pressed")).toBe("false")

    await user.click(before)

    const after = screen.getByRole("button", { name: "In comparison" })
    expect(after.getAttribute("aria-pressed")).toBe("true")
    expect(ids(compareStore)).toEqual(["p1"])
  })

  // Test 2 (AC4 of this story)
  it("leaves the selection unchanged when an already selected product is clicked again", async () => {
    const { CompareButton, compareStore } = await load()
    const user = userEvent.setup()
    compareStore.add("p1")

    render(createElement(CompareButton, { productId: "p1" }))
    await user.click(screen.getByRole("button", { name: "In comparison" }))
    await user.click(screen.getByRole("button", { name: "In comparison" }))

    expect(ids(compareStore)).toEqual(["p1"])
    expect(
      screen.getByRole("button", { name: "In comparison" }).getAttribute("aria-pressed")
    ).toBe("true")
    expect(screen.getByRole("status").textContent).toBe("")
  })

  // Test 3 (AC3 of this story)
  it("shows the limit message when a fifth product is clicked and keeps the original 4", async () => {
    const { CompareButton, compareStore } = await load()
    const user = userEvent.setup()
    ;["p1", "p2", "p3", "p4"].forEach((id) => compareStore.add(id))

    render(createElement(CompareButton, { productId: "p5" }))
    expect(screen.getByRole("status").textContent).toBe("")

    await user.click(screen.getByRole("button", { name: "Compare" }))

    expect(screen.getByRole("status").textContent).toContain("up to 4 products")
    expect(ids(compareStore)).toEqual(["p1", "p2", "p3", "p4"])
    expect(screen.getByRole("button", { name: "Compare" })).toBeTruthy()
  })

  // Test 4 (AC1, AC2, AC4 of this story: card and detail page share one store)
  it("shares one store between two CompareButton instances", async () => {
    const { CompareButton, compareStore } = await load()
    const user = userEvent.setup()
    ;["p3", "p4", "p5"].forEach((id) => compareStore.add(id))

    render(
      createElement(
        Fragment,
        null,
        createElement("div", { "data-testid": "card" }, createElement(CompareButton, { productId: "p1" })),
        createElement("div", { "data-testid": "detail" }, createElement(CompareButton, { productId: "p2" }))
      )
    )

    const buttons = screen.getAllByRole("button", { name: "Compare" })
    expect(buttons).toHaveLength(2)

    // Adding p1 through the first button fills the 4th slot of the shared store.
    await user.click(buttons[0])
    expect(screen.getByRole("button", { name: "In comparison" })).toBeTruthy()
    expect(ids(compareStore)).toEqual(["p3", "p4", "p5", "p1"])

    // The second button now sees the full store and is refused.
    await user.click(screen.getByRole("button", { name: "Compare" }))
    const statuses = screen.getAllByRole("status")
    expect(statuses[1].textContent).toContain("up to 4 products")
    expect(statuses[0].textContent).toBe("")
    expect(ids(compareStore)).toEqual(["p3", "p4", "p5", "p1"])
  })

  // Test 5 (AC5 of this story)
  it("shows the selected state for a product restored from localStorage", async () => {
    window.localStorage.setItem(
      STORAGE_KEY,
      JSON.stringify({ version: 1, items: [{ productId: "p1", addedAt: 1 }] })
    )
    const { CompareButton } = await load()

    render(createElement(CompareButton, { productId: "p1" }))

    const button = screen.getByRole("button", { name: "In comparison" })
    expect(button.getAttribute("aria-pressed")).toBe("true")
  })
})
```

## Verify before building

- Story 1 is merged first. It provides `compareStore`, `AddResult`, `CompareItem`, `MAX_COMPARE_ITEMS`, `src/index.ts`, the package `tsconfig.json` (`jsx: "react-jsx"`, `lib` with `DOM`) and `vitest.config.ts` (jsdom environment, `src/**/*.spec.tsx` included).
- Relative imports in the new files (`../core/compare-store`, `./use-compare`) follow the extension convention Story 1 settled on after checking `packages/admin/admin-shared` under `Node16`.
- `useSyncExternalStore` needs React 18 or later. The package peer range is `react >=18`, and the root installs React 19. React 19 has no global `JSX` namespace, which is why the component's return type is `ReactElement`.
- `@testing-library/react` and `@testing-library/user-event` (v14, for `userEvent.setup()`) resolve from the root `package.json`. The spec does not need `@testing-library/jest-dom`.
- `vi.resetModules()` resets only modules that vitest processes. `react` is normally externalised from `node_modules`, so the spec's static `react` import and the component's `react` import share one instance. If a duplicate React instance still appears, check how `packages/admin/dashboard` handles React in its vitest setup (verify in its vitest config).
- `repo-context/medusa-appli.md` lists no test or lint command. Run `yarn workspace @medusajs/storefront-compare test` and record the working command.
