# Plan — PER-402 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: quick_fix
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

A small client-side fix in the admin dashboard: invalidate the inventory item levels query cache after the batch location levels mutation succeeds. It fits quick_fix.

## Steps

1. [ ] **analyst (inline_story)** — The ticket is already specific, so one inline story with acceptance criteria and tech notes is enough for Dev to code from.
   - focus: Keep the story to the batch inventory location levels mutation in the admin dashboard. It should invalidate the inventory item levels query keys on success so the Locations table refreshes without a manual reload. Include the regression test for cache invalidation as part of the story, and make clear that no backend, API or schema change is involved.
2. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
3. [ ] **dev** _(auto)_ — Loop delivery.
4. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
5. [ ] **open_pr** _(auto)_ — Loop delivery.
6. [ ] **pr_review** _(auto)_ — Loop delivery.
7. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — The scope and acceptance criteria are clear and the fix has no user-facing product decisions to sign off.
- **architect** — No new component, API, schema or cross-repo contract is involved; this is a cache invalidation in existing client code.
- **scrum_master** — The work is one story in one repo and does not need a breakdown.
- **designer** — The ticket names the exact mutation and the cache to invalidate, so no file-by-file plan is needed.
- **test_architect** — The single regression-test requirement is covered in the inline story.
- **critic** — There is only one spec document, so there is nothing to cross-check.
