# Plan — PER-405 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: feature_with_architecture
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

Product comparison adds a new storefront page, a new Compare action and stored browser state, so the loop with an HLD fits.

## Steps

1. [x] **analyst (requirements)** — The ticket needs Given/When/Then requirements for each of the 8 acceptance criteria.
   - focus: Cover the limit of 4 products, duplicate prevention, remove one, Clear All, and persistence in browser storage. State what the page shows when a product is unavailable or has no variants.
2. [x] **architect (hld)** — The ticket adds a new page, a shared compare state, and a stored browser key. The storefront location in this repo is not clear.
   - focus: Find where the storefront code lives in `medusa-appli`. Define the compare state shape and the browser storage key. Name the existing store API fields that give price, variants and availability. State what happens when stored products no longer exist.
3. [x] **scrum_master (breakdown)** — The work splits into separate stories: compare state and storage, Compare buttons, and the comparison page.
   - focus: Order the stories so the compare state and persistence come before the UI that uses them.
4. [x] **designer (lld)** — Each story needs a file plan across product cards, product detail page, the new page and the state module.
   - focus: List the files to change or add for the Compare button on the card and on the detail page, the state module, and the comparison page.
5. [x] **test_architect (tests)** — The acceptance criteria have edge cases that need tests: the limit of 4, duplicates and persistence.
   - focus: Map the tests 1:1 to the 8 acceptance criteria. Include a test for a fifth product, a repeated add, and a reload that keeps the selection.
6. [x] **merge_pack (pack)** _(auto)_ — Loop feature_with_architecture: Deterministic merged_plan.md from ordered specs and story summaries.
7. [x] **critic (consistency_check)** — Several spec documents must agree on the limit, the storage key and the displayed fields.
8. [x] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
9. [x] **dev** _(auto)_ — Loop delivery.
10. [x] **pre_pr_qa** _(auto)_ — Loop delivery.
11. [x] **open_pr** _(auto)_ — Loop delivery.
12. [ ] **pr_review** _(auto)_ — Loop delivery.
13. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — The ticket states the scope and 8 clear acceptance criteria, so no product sign-off is needed.
