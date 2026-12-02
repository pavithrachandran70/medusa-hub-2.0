# Requirements — PER-402: Fix stale inventory location levels after bulk stock quantity update

## Summary

An admin saves a new stocked quantity for an inventory item in the **Edit stock levels** drawer. The save succeeds in the backend, but the Locations table keeps showing the old quantity. The cause is that the inventory item levels query cache is not invalidated after the batch inventory location levels mutation succeeds.

The fix is to invalidate that cache after a successful batch update, so the Locations table shows fresh data without a manual reload.

**Scope:** the batch inventory location levels mutation in the admin dashboard (`packages/admin/dashboard`). The mutation hook and the inventory item levels query keys live in the dashboard's inventory API hooks. Verify the exact names in `packages/admin/dashboard/src/hooks/api/inventory.tsx`.

**Out of scope:** no backend, API, or schema change is involved. The backend already saves the update correctly.

## Acceptance Criteria

1. **Updating the stocked quantity from the Admin Dashboard**
   - **Given** an admin is viewing an inventory item that has stock at one or more locations
   - **When** they change the stocked quantity in the Edit stock levels drawer and save
   - **Then** the batch update succeeds and the drawer completes as it does today.

2. **Updated quantity appears immediately in the Locations table**
   - **Given** the batch update from AC 1 has succeeded
   - **When** the admin returns to the inventory item's Locations table
   - **Then** the table shows the new stocked quantity immediately, not the previous one.

3. **No manual browser refresh required**
   - **Given** the batch update has succeeded
   - **When** the Locations table is displayed after the update
   - **Then** the new quantity is visible without the admin reloading the browser page.

4. **Available quantity reflects the updated inventory data**
   - **Given** the batch update has succeeded
   - **When** the Locations table is displayed
   - **Then** the available quantity shown matches the updated inventory data returned by the backend.

5. **Existing inventory update functionality keeps working**
   - **Given** the existing inventory update flows in the Admin Dashboard
   - **When** an admin uses them, including the Edit stock levels drawer and its success and error handling
   - **Then** they behave as before. The only change is that the inventory item levels query cache is invalidated after the batch inventory location levels mutation succeeds.

6. **Regression tests cover query cache invalidation**
   - **Given** the batch inventory location levels mutation
   - **When** the automated tests run
   - **Then** there is at least one regression test that:
     - fails if the inventory item levels query cache is not invalidated after a successful batch update, and
     - passes once it is invalidated.

## Clarifications

These clarify the ACs above and add no new criteria.

- Invalidation applies only on a **successful** batch update. A failed update leaves the cache as it was, and the existing error behaviour is unchanged (AC 5).
- "Inventory item levels query cache" means the cached data the Locations table reads for an inventory item's location levels. Verify the exact query key in `packages/admin/dashboard/src/hooks/api/inventory.tsx`.
- Where the repo already has tests for the dashboard inventory hooks, the regression tests for AC 6 should sit alongside them. Verify the location in `packages/admin/dashboard`.

## Out of Scope

- Backend, API, workflow, or database schema changes.
- Changes to other mutations or other query caches, unless an existing AC requires them.
- Redesign of the Edit stock levels drawer or the Locations table.
