```json
[
  {
    "path": "storefront/src/pages/compare/index.tsx",
    "line": 78,
    "body": "`ComparePage` calls `getDefaultDeps()` before it renders anything, and `getDefaultDeps()` throws when no `region_id` is in `localStorage`. It also throws during server rendering, because `readRegionId()` returns null when `window` is undefined. With default props the page therefore crashes instead of showing the empty-state message, even when the comparison list is empty. This breaks AC4 (empty list shows the empty-state message and no columns). It also breaks the AC8 clarification that a fresh browser or device starts with its own empty list: opening the comparison page there throws. The region lookup should happen only when there are ids to fetch, or the empty state should render without needing a region."
  }
]
```
