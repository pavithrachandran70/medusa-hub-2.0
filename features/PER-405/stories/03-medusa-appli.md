# Story 03-medusa-appli: Compare button on product cards and the product detail page

**Repo:** `medusa-appli` (base branch `develop`)

## Context

This story lets customers add a product to the comparison list from a product card and from a product detail page. It uses the list from Story 1 (`useCompare`, `add`, `has`) and shows the limit message when the list is full. It changes no list logic and makes no backend change.

**Path caveat.** `repo-tree/medusa-appli` and `repo-context/medusa-appli.md` show no storefront application, no product card component and no product detail page.

- The new files below follow the HLD and Stories 1 and 2. They sit under `storefront/` and are new.
- The two existing files (product card, product detail page) are not in the visible tree, so this LLD cannot name their paths. Before starting, search the repo for the product card component and the product detail page, and use their real paths. If a storefront exists outside the visible tree, keep the same sub-paths under its real root. If none exists in `medusa-appli`, this story is blocked (HLD Risk 1).
- The framework is assumed to be React with `.tsx`, as in `packages/admin/dashboard`. Verify this in the storefront root.

**Clarification from PR review (comment 4800553007).** The review found a crash on the comparison page. `ComparePage` called `getDefaultDeps()` before rendering, and `getDefaultDeps()` threw when no `region_id` was in `localStorage` or when `window` was undefined (server rendering). With an empty list the page then crashed instead of showing the empty state (AC4), and a fresh browser or device could not open the page (AC8 clarification). That code is in Story 04 and is fixed there: the region lookup must happen only when there are ids to fetch, and the empty state must render without a region. This story is affected in one way only. `CompareButton` must never depend on a region id, on the network, or on `getDefaultDeps()`, so it renders and works with an empty list, in a fresh browser, and during server rendering. See the Algorithm notes.

Existing files this story reads but does not change:
- `storefront/src/lib/compare/use-compare.tsx` (Story 1): `useCompare()` returns `{ ids, has, add, remove, clear }`.
- `storefront/src/lib/compare/constants.ts` (Story 1): `COMPARE_LIMIT`.
- `package.json` (root): read the real test command and runner here. `repo-context` leaves it empty.

## Acceptance Criteria

1. Given a customer is viewing any list of product cards, when the cards render, then every product card shows a Compare button. (AC1)
2. Given a customer is viewing a product detail page, when the page renders, then it shows a Compare button for that product. (AC1)
3. Given the list holds fewer than 4 products, when the customer clicks Compare on a product not in the list, then the product is added. (AC2)
4. Given the list holds 4 products, when the customer clicks Compare on a fifth, different product, then it is not added and the customer sees a message that the limit of 4 has been reached. (AC2)
5. Given a product is already in the list, when the customer clicks Compare on it again, then the list is unchanged and the product appears only once. (AC3)
6. Given the list holds 4 products, when the customer clicks Compare on one of them, then the list is unchanged and no limit message is shown. (AC3)

## File plan

### `storefront/src/components/compare/compare-button.tsx` (new)

The Compare button, used on the card and on the detail page. It holds no list logic. It calls `add` and `has` from `useCompare` and shows the result. It needs no region id, no product fetch and no deps object, so it cannot fail for the reason found in the PR review.

Imports: `useState` from `react`, `COMPARE_LIMIT` from `../../lib/compare/constants`, `useCompare` from `../../lib/compare/use-compare`. Adjust the relative paths or alias to the storefront's convention. Do not import `getDefaultDeps`, `fetchCompareProducts` or anything from `storefront/src/pages/compare/index.tsx`.

#### Function: `CompareButton`

Signature: `CompareButton({ productId }: CompareButtonProps): JSX.Element`. It is a named export. It has no existing callers because the file is new. The card and the detail page are its callers.

- Read `{ has, add } = useCompare()` with the default shared store.
- Hold `limitReached` in local state, `useState(false)`.
- Compute `added = has(productId)`.
- Render a fragment with:
  - a `<button type="button">` with `aria-pressed={added}`. Its label is "Added to compare" when `added`, otherwise "Compare". The button stays enabled in both states, because a repeat click is the duplicate case of AC3.
  - a message element, rendered only when `limitReached && !added`. It has `role="status"` and the text "You can compare up to 4 products. Remove one to add another." Build the number from `COMPARE_LIMIT` instead of repeating a literal. The wording is a design choice and does not change any criterion.
- The first client render shows "Compare" because Story 1's hook returns the empty list until the client reads storage. The label may flip once to "Added to compare" after hydration (HLD Risk 6).

#### Function: `handleClick` (internal closure inside `CompareButton`)

Signature: `handleClick(event: React.MouseEvent<HTMLButtonElement>): void`.

1. Call `event.preventDefault()` and `event.stopPropagation()`. A card is often wrapped in a link, and a click on Compare must not navigate.
2. Call `const result = add(productId)`.
3. Call `setLimitReached(result === "limit_reached")`.
   - `"added"` hides any old message.
   - `"duplicate"` shows no message and the button stays in the "added" state.
   - `"limit_reached"` shows the message and the list is unchanged, because `add` refused it.

### The existing product card component (path to be found by search; not in the visible tree)

One import and one element. Change nothing else in the file.

#### Function: the card's render function (name to be confirmed in the real file)

- Add `import { CompareButton } from "<path to>/components/compare/compare-button"` next to the existing imports.
- In the returned markup, add `<CompareButton productId={<the product id the card already has>} />` in the card's actions area. Find the id by name in the card's props, for example `product.id`. Verify the real prop name.
- No other element, prop or style in the card changes.

### The existing product card test file (path to be found by search, or a new file beside the card)

Adds test 6 from `## Tests`. If the card already has a test file, add one `it` block and no other change. Otherwise create `<card name>.spec.tsx` beside the card.

### The existing product detail page (path to be found by search; not in the visible tree)

One import and one element. Change nothing else in the file.

#### Function: the page's render function (name to be confirmed in the real file)

- Add the same `CompareButton` import.
- In the returned markup, add `<CompareButton productId={<the product id the page already has>} />` near the add-to-cart area. Verify the real variable name.
- No other element, prop or style in the page changes.

### The existing product detail page test file (path to be found by search, or a new file beside the page)

Adds test 7 from `## Tests`, in the same way as the card test.

### `storefront/src/components/compare/__tests__/compare-button.spec.tsx` (new)

Covers tests 1 to 5 of the breakdown Verification Approach: the label and state, a click that adds, the limit message, a duplicate click, and a duplicate click at 4. It renders the real `CompareButton` against the shared `compareStore` from Story 1 on jsdom's `localStorage`. It resets that store in `beforeEach`. Test 1 renders the button with an empty list and no region stored, which shows the button needs neither. The test code is under `## Tests`.

### Not touched

- `storefront/src/lib/compare/*` (Stories 1 and 2): the add, limit and duplicate logic stays where it is.
- `storefront/src/pages/compare/index.tsx` (Story 04): the fix for the review comment (region lookup only when there are ids to fetch, empty state without a region) is made there, not in this story.
- `packages/medusa`, `packages/modules/*`, `packages/core/*`, `integration-tests/*`: no backend change.
- Root `package.json`, `jest.config.js`, `define_jest_config.js`: unchanged. Root `package.json` lists `@testing-library/react`, `@testing-library/user-event` and `jsdom`. The root jest transform in `define_jest_config.js` matches only `.ts` and `.js` files, so the `.tsx` tests need the storefront's own runner. Verify how the storefront runs `.tsx` tests and do not guess.

## Interfaces

```ts
// compare-button.tsx
export type CompareButtonProps = {
  productId: string
}

export function CompareButton(props: CompareButtonProps): JSX.Element
```

Used from Story 1, unchanged:

```ts
// use-compare.tsx
export type UseCompareResult = {
  ids: readonly string[]
  has: (productId: string) => boolean
  add: (productId: string) => AddResult // "added" | "duplicate" | "limit_reached"
  remove: (productId: string) => void
  clear: () => void
}
export function useCompare(store?: CompareStore): UseCompareResult

// constants.ts
export const COMPARE_LIMIT = 4
```

## Algorithm notes

- **Result mapping:** the click calls `add` once and maps the result.

  | `add` result | List | Button label after | Limit message |
  |---|---|---|---|
  | `added` | grows by one | Added to compare | hidden |
  | `duplicate` | unchanged | Added to compare | hidden |
  | `limit_reached` | unchanged | Compare | shown |

- **Duplicate at 4:** Story 1's `add` checks duplicate before limit (HLD ADR-3). A click on a product already in a list of 4 therefore returns `duplicate` and shows no limit message (AC3 clarification).
- **Message lifetime:** `limitReached` is replaced on every click. The message shows only while `limitReached && !added`. If the product enters the list in another way, the message disappears.
- **Where the limit is decided:** only in the store. The button never counts the list itself. It reads the `limit_reached` result, which keeps the limit in one place.
- **Click handling:** `preventDefault` and `stopPropagation` keep a click on Compare from opening a link that wraps the card.
- **One button per product:** the list holds ids only, so the same `CompareButton` works on the card and on the detail page. Both use the shared store, so the state agrees across them.
- **Server rendering:** nothing in the button reads `localStorage`. All reads go through Story 1's hook.
- **No region or network dependency (PR review clarification):** the button works only from the product id and the shared store. It never reads a region id, never calls the store API, and never calls `getDefaultDeps()`. A fresh browser or device with an empty list, no stored region, or server rendering therefore renders the button and adds products without any error. This keeps AC1, AC2 and the AC8 clarification true on cards and detail pages even if the comparison page has not been opened.

## Tests

There are 7 tests, matching the breakdown Verification Approach count for this story: 5 in `compare-button.spec.tsx` and 1 each in the card and detail page test files. The runner here is jest with the `@testing-library/react` and `@testing-library/user-event` packages from the root `package.json`. Verify the storefront runner and the jsdom setup. Only the docblock and `jest.fn` would change under vitest.

Mapping of tests to this story's acceptance criteria and to the ticket ACs:

| # | Test | File | Story AC | Ticket AC |
|---|---|---|---|---|
| 1 | Shows the Compare label and the not-added state when the id is not in the list (the state before an add), with an empty list and no stored region | `compare-button.spec.tsx` | 3 (precondition) | AC1, AC2 |
| 2 | A click adds the product and shows the added state | `compare-button.spec.tsx` | 3 | AC2 |
| 3 | With 4 other products listed, a click on a fifth leaves the list unchanged and shows the limit message | `compare-button.spec.tsx` | 4 | AC2 |
| 4 | A click on a product already in the list leaves the list unchanged and shows no message | `compare-button.spec.tsx` | 5 | AC3 |
| 5 | A click on a product already in a list of 4 leaves the list unchanged and shows no limit message | `compare-button.spec.tsx` | 6 | AC3 |
| 6 | The product card renders a Compare button for its product | existing card test file, or a new one beside the card | 1 | AC1 |
| 7 | The product detail page renders a Compare button for its product | existing page test file, or a new one beside the page | 2 | AC1 |

The planner's cases are covered as follows:
- **Fifth product:** test 3.
- **Repeated add:** tests 4 and 5.
- **Reload that keeps the selection (ticket AC8):** this story adds no storage code, so it is not tested here. Story 1 test 7 and Story 4 test 11 own it.
- **Ticket AC4 to AC8:** the comparison page and storage belong to Stories 1, 2 and 4. The empty-list and no-region crash from the PR review is covered by a Story 04 test.

`storefront/src/components/compare/__tests__/compare-button.spec.tsx` (tests 1 to 5):

```tsx
/**
 * @jest-environment jsdom
 */
import { render, screen } from "@testing-library/react"
import userEvent from "@testing-library/user-event"
import { CompareButton } from "../compare-button"
import { compareStore } from "../../../lib/compare/compare-store"

const getButton = () => screen.getByRole("button", { name: /compare/i })

describe("CompareButton", () => {
  beforeEach(() => {
    compareStore.clear()
    window.localStorage.clear()
  })

  it("shows the Compare label and the not-added state when the id is not in the list", () => {
    // localStorage is empty here: no compare list and no region id.
    // The button must render without either.
    render(<CompareButton productId="prod_1" />)

    const button = getButton()
    expect(button).toHaveTextContent("Compare")
    expect(button).toHaveAttribute("aria-pressed", "false")
    expect(screen.queryByRole("status")).toBeNull()
  })

  it("adds the product on click and shows the added state", async () => {
    render(<CompareButton productId="prod_1" />)

    await userEvent.click(getButton())

    expect(compareStore.getIds()).toEqual(["prod_1"])
    expect(getButton()).toHaveAttribute("aria-pressed", "true")
    expect(getButton()).toHaveTextContent("Added to compare")
  })

  it("leaves the list unchanged and shows the limit message when 4 other products are listed", async () => {
    ;["a", "b", "c", "d"].forEach((id) => compareStore.add(id))
    render(<CompareButton productId="prod_5" />)

    await userEvent.click(getButton())

    expect(compareStore.getIds()).toEqual(["a", "b", "c", "d"])
    expect(screen.getByRole("status")).toHaveTextContent(/up to 4 products/i)
    expect(getButton()).toHaveAttribute("aria-pressed", "false")
  })

  it("leaves the list unchanged and shows no message when the product is already in the list", async () => {
    compareStore.add("prod_1")
    compareStore.add("prod_2")
    render(<CompareButton productId="prod_1" />)

    await userEvent.click(getButton())

    expect(compareStore.getIds()).toEqual(["prod_1", "prod_2"])
    expect(screen.queryByRole("status")).toBeNull()
    expect(getButton()).toHaveAttribute("aria-pressed", "true")
  })

  it("leaves the list unchanged and shows no limit message when the product is already in a list of 4", async () => {
    ;["a", "b", "c", "d"].forEach((id) => compareStore.add(id))
    render(<CompareButton productId="c" />)

    await userEvent.click(getButton())

    expect(compareStore.getIds()).toEqual(["a", "b", "c", "d"])
    expect(screen.queryByRole("status")).toBeNull()
  })
})
```

The product card test (test 6). Add it to the card's existing test file, or create one beside the card. Set the import path and the props from the real component. The placeholders in angle brackets must be replaced before the test is committed:

```tsx
/**
 * @jest-environment jsdom
 */
import { render, screen } from "@testing-library/react"
import { ProductCard } from "<path to the existing product card>"

it("renders a Compare button for its product", () => {
  render(<ProductCard product={{ id: "prod_1", title: "Test product" /* real props */ }} />)

  expect(screen.getByRole("button", { name: /compare/i })).toBeInTheDocument()
})
```

The product detail page test (test 7). Add it to the page's existing test file, or create one beside the page. Replace the placeholders from the real component, including any router or data provider it needs:

```tsx
/**
 * @jest-environment jsdom
 */
import { render, screen } from "@testing-library/react"
import { ProductDetailPage } from "<path to the existing product detail page>"

it("renders a Compare button for its product", () => {
  render(<ProductDetailPage product={{ id: "prod_1", title: "Test product" /* real props */ }} />)

  expect(screen.getByRole("button", { name: /compare/i })).toBeInTheDocument()
})
```

## Dependencies

- Story 1: provides `add`, `has`, `useCompare`, `compareStore` and `COMPARE_LIMIT`.

## Out of Scope

- The comparison page and its remove and Clear All controls: Story 4. This includes the fix for review comment 4800553007: `getDefaultDeps()` and the region lookup must run only when there are ids to fetch, and the empty state must render without a region.
- Changing the add, limit or duplicate logic: Story 1.
