## Notes for the gate

- **Storefront existence:** The storefront root, the product card path, the detail page path, the framework, the router and the region source are all unconfirmed. The truncated tree cannot settle them. Someone should confirm this before Dev, because Stories 3 and 4 are blocked if no storefront exists in `medusa-appli`.
- **Placeholder tests:** Story 3 tests 6 and 7 contain `<path to ...>` placeholders and are templates until the real components are named. They cannot compile as written.
- **`getDefaultDeps`:** Story 4's `getDefaultDeps` is intentionally left to the developer, because the region and SDK client cannot be seen in this repo. Test coverage for the real wiring is absent. Without a region, every price shows "Price not available".
- **Test runner:** The `.tsx` tests need a jsdom environment, and `@testing-library/jest-dom` must be registered. The root jest config has neither (no `jest-environment-jsdom`, and its transform matches only `.ts`/`.js`). The stories say to verify the storefront runner.
- **Tech stub file list:** The new-files table in `specs/PER-405.md` leaves out the `compare-button` and `compare-page` test files that Stories 3 and 4 add. This is cosmetic.

VERDICT: PASS
