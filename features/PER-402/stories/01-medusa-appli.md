# Story PER-402: Invalidate inventory item levels cache after batch stock update

## Track and scope

- **Track:** Quick (single story, single repo: `medusa-appli`)
- **Area:** admin dashboard, `packages/admin/dashboard`
- **Change type:** client-side cache invalidation in an existing mutation hook
- **No backend, API, workflow or schema change is involved.** The backend already saves the update correctly.

## Story

As an admin, when I save a new stocked quantity in the **Edit stock levels** drawer, I want the Locations table to show the new quantity immediately. I should not need to reload the browser.

## Problem

The batch inventory location levels mutation succeeds, but the inventory item levels query cache is not invalidated afterwards. The Locations table reads from that cache, so it keeps showing the previous quantity.

## Acceptance Criteria

These are the ticket and requirements ACs, with the same wording and count.

1. **Updating the stocked quantity from the Admin Dashboard.** Given an admin is viewing an inventory item that has stock at one or more locations, when they change the stocked quantity in the Edit stock levels drawer and save, then the batch update succeeds and the drawer completes as it does today.
2. **Updated quantity appears immediately in the Locations table.** Given the batch update from AC 1 has succeeded, when the admin returns to the inventory item's Locations table, then the table shows the new stocked quantity immediately, not the previous one.
3. **No manual browser refresh required.** Given the batch update has succeeded, when the Locations table is displayed after the update, then the new quantity is visible without the admin reloading the browser page.
4. **Available quantity reflects the updated inventory data.** Given the batch update has succeeded, when the Locations table is displayed, then the available quantity shown matches the updated inventory data returned by the backend.
5. **Existing inventory update functionality keeps working.** Given the existing inventory update flows in the Admin Dashboard, when an admin uses them, including the Edit stock levels drawer and its success and error handling, then they behave as before. The only change is that the inventory item levels query cache is invalidated after the batch inventory location levels mutation succeeds.
6. **Regression tests cover query cache invalidation.** Given the batch inventory location levels mutation, when the automated tests run, then there is at least one regression test that fails if the inventory item levels query cache is not invalidated after a successful batch update, and passes once it is invalidated.

### Clarifications (not new ACs)

- Invalidation happens only on a successful batch update. A failed update leaves the cache as it was, and the existing error behaviour is unchanged (AC 5).
- "Inventory item levels query cache" means the cached data the Locations table reads for an inventory item's location levels.

## Tech spec

### File to change

`packages/admin/dashboard/src/hooks/api/inventory.tsx`

This file holds the dashboard's inventory API hooks, the batch inventory location levels mutation hook, and the inventory query keys. Verify the exact hook and query-key names in this file before editing. Do not rename any exports.

### Change

1. In `packages/admin/dashboard/src/hooks/api/inventory.tsx`, find the mutation hook that wraps the batch inventory item location levels call. This is the one the Edit stock levels drawer uses.
2. Look at its `onSuccess` handler:
   - It may already invalidate some inventory queries, for example the inventory item lists or detail queries.
   - It may not invalidate the inventory item levels query that the Locations table reads. This is the cause of the bug.
3. Inside `onSuccess`, add `queryClient.invalidateQueries({ queryKey: <inventory item levels query key for this inventory item> })`. Use the query key factory that the levels query hook already uses, so the key matches exactly.
   - Verify in the same file how the levels query and its key factory are defined. Use the same factory, scoped to the inventory item the mutation was called for.
   - Verify how the hook receives the inventory item id, for example as a hook argument or in the mutation variables.
4. Keep every existing invalidation in `onSuccess`.
5. Keep the call to the caller's own `options?.onSuccess?.(data, variables, context)`, in whatever form the hook has today, and keep its position relative to the invalidations. This keeps the drawer's success handling unchanged (AC 1, AC 5).
6. Do not add invalidation to `onError` or `onSettled`. A failed update must not change the cache (clarification).

### Callers

The change is internal to the hook. Its signature and return type stay the same. The existing callers need no edit. Verify them with a search for the hook name under `packages/admin/dashboard/src`. One caller is expected to be the Edit stock levels drawer.

### Why this meets ACs 2 to 4

After a successful batch update, invalidating the levels query makes the active Locations table query refetch from the backend. The table then shows the backend's current stocked and available quantities with no page reload.

### Regression tests (AC 6)

Place the tests alongside any existing tests for the dashboard hooks. Verify the location and the test runner setup in `packages/admin/dashboard` (its `package.json` and jest or vitest config). If no hook tests exist yet, create a new test file next to `packages/admin/dashboard/src/hooks/api/inventory.tsx` and follow the runner config already in that package. Do not add a new test framework.

Approach: render the mutation hook with a `QueryClientProvider`. Mock the SDK batch call, and spy on `queryClient.invalidateQueries`. Alternatively, seed the levels query in the client and assert it is marked invalidated. Use the real query key factory from `inventory.tsx` in the assertions, not a hard-coded key.

Tests:

1. **Invalidates the levels cache on success.** With the SDK batch call resolving, call `mutate` and assert that `invalidateQueries` was called with the inventory item levels query key for that inventory item. This fails before the fix and passes after it (AC 6).
2. **Does not invalidate on failure.** With the SDK batch call rejecting, assert that the levels query key is not invalidated (clarification, AC 5).
3. **Caller `onSuccess` still runs.** Pass an `onSuccess` option, resolve the call, and assert it is called once. This confirms existing behaviour is preserved (AC 5).

AC 1 to 4 are behaviour at the UI level. They are met through the invalidation proven by tests 1 and 3 and checked manually below. No UI end-to-end test is added.

### Manual verification

1. In the Admin Dashboard, open an inventory item with stock at a location.
2. Open Edit stock levels, change the stocked quantity and save.
3. Confirm the Locations table shows the new stocked quantity, and an available quantity consistent with it, without a browser refresh.
4. Confirm a failed save, for example when the backend is unreachable, still shows the existing error handling and leaves the table unchanged.

## Out of scope

- Backend, API, workflow or database schema changes.
- Changes to other mutations or other query caches.
- Redesign of the Edit stock levels drawer or the Locations table.

## Definition of done

- `onSuccess` of the batch inventory location levels mutation in `packages/admin/dashboard/src/hooks/api/inventory.tsx` invalidates the inventory item levels query for the affected inventory item.
- The existing invalidations and the caller `onSuccess` behaviour are unchanged.
- The 3 regression tests above exist and pass, and the existing dashboard tests still pass.
- The repo's lint passes for the changed files. The repo context lists no lint or test commands, so verify them in `packages/admin/dashboard/package.json`.
