# Plan — PER-404 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: feature_with_architecture
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

A customer-facing product comparison feature (Compare buttons, a comparison page, and a selection that persists across visits) that splits into several separately buildable stories, so it gets the architecture loop.

## Steps

1. [x] **analyst (requirements)** — The ticket needs Given/When/Then requirements covering the 4-product limit, duplicate prevention, remove and Clear All, and persistence.
   - focus: Cover the edge cases: adding a fifth product, adding a duplicate, a persisted product that is no longer available, and an empty comparison page. Note that the repo map shows no storefront package, so record where the storefront lives as an open question.
2. [x] **tpm_gate (review)** — The ticket says 'storefront' but the repo is the Medusa monorepo with no storefront package, and the behaviour on the comparison page needs product sign-off.
3. [x] **architect (hld)** — The feature adds a new page, shared comparison state that survives reloads, and a data source for variants and availability across several UI entry points.
   - focus: Decide where the comparison UI lives. Define the client state and browser-storage schema (key name, shape, versioning). Decide how product data is fetched for the comparison page and whether the existing Store API already returns variants and availability or needs additions.
4. [x] **scrum_master (breakdown)** — The work splits into stories a developer would pick up separately: comparison state and persistence, Compare buttons on cards and detail pages, and the comparison page.
   - focus: Order the stories so the state and persistence layer comes first, then the buttons, then the comparison page with remove and Clear All.
5. [ ] **designer (lld)** — Each story needs a file plan, since the storefront location and component structure are not obvious from the repo.
6. [ ] **test_architect (tests)** — The acceptance criteria have edge cases worth pinning as tests: max 4, no duplicates, removal, Clear All, and persistence on reload.
7. [ ] **merge_pack (pack)** _(auto)_ — Loop feature_with_architecture: Deterministic merged_plan.md from ordered specs and story summaries.
8. [ ] **critic (consistency_check)** — Requirements, HLD, stories and tests must agree on the 4-product limit and the persistence behaviour.
9. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
10. [ ] **dev** _(auto)_ — Loop delivery.
11. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
12. [ ] **open_pr** _(auto)_ — Loop delivery.
13. [ ] **pr_review** _(auto)_ — Loop delivery.
14. [ ] **merge** _(auto)_ — Loop delivery.
