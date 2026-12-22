# product-init — What Goes in Each Repo

Read by `product-init` Step 6. **Only add what is missing — never overwrite.**

The handbook layout below follows `conventions/paths.md` (appse-core). If the two
disagree, `conventions/paths.md` wins — tell the user, and use its layout.

---

## Specs repo — `{specs-repo}`

```
{specs-repo}/
├── README.md
├── .appse/
│   └── skills-config.yaml            ← Step 7, from product-config.template.yaml
├── handbook/
│   ├── index.md
│   ├── meta.json
│   ├── azdo-config.md                ← board organisation, project, area path
│   ├── product/
│   │   ├── index.md
│   │   ├── epics/index.md
│   │   ├── releases/index.md
│   │   ├── handoffs/index.md
│   │   ├── insights/.gitkeep
│   │   └── competitors/.gitkeep
│   ├── engineering/
│   │   ├── index.md
│   │   ├── architecture/
│   │   │   ├── decisions/.gitkeep
│   │   │   ├── reviews/.gitkeep
│   │   │   └── system-design/.gitkeep
│   │   ├── specs/.gitkeep
│   │   └── deployments/env/.gitkeep
│   ├── design/handoffs/.gitkeep
│   ├── design-system/.gitkeep
│   ├── playbooks/.gitkeep
│   └── guidelines/.gitkeep
└── planning/.gitkeep                 ← Planning Hub records (/pm-plan)
```

**Not created here — the owning skill writes them:**

| File | Written by |
|------|------------|
| `handbook/product/prd.md` | `/pm-prd` |
| `handbook/engineering/architecture/overview.md`, `stack.md`, `patterns.md` | `/arch-design` |
| `handbook/design-system/index.md`, `layout.md` | the design team |
| `handbook/engineering/deployments/image-map.json` | `/ops-build` |

### A product's tree

Used by "add a product" ([add-product.md](add-product.md)) — once per product under
`handbook/products/{product}/`, and once for the shared tree at `handbook/platform/`.
It is the same `product/` and `engineering/` layout as above, one level down.

```
handbook/
├── platform/                         ← shared by every product — same tree as below
└── products/
    ├── index.md
    ├── meta.json
    └── {product}/
        ├── index.md                  ← the product's name and one line on what it is
        ├── meta.json
        ├── product/
        │   ├── index.md
        │   ├── epics/index.md
        │   ├── releases/index.md
        │   ├── handoffs/index.md
        │   ├── insights/.gitkeep
        │   └── competitors/.gitkeep
        ├── engineering/
        │   ├── index.md
        │   ├── architecture/
        │   │   ├── decisions/.gitkeep
        │   │   ├── reviews/.gitkeep
        │   │   └── system-design/.gitkeep
        │   ├── specs/.gitkeep
        │   └── deployments/env/.gitkeep
        ├── design/handoffs/.gitkeep
        └── discovery/.gitkeep
```

`handbook/design-system/`, `handbook/playbooks/`, `handbook/guidelines/`,
`handbook/azdo-config.md` and `planning/` stay where they are — every product shares
them. Never copy them under a product.

Not created here: `prd.md` (`/pm-prd`), the architecture pages (`/arch-design`),
`image-map.json` (`/ops-build`).

### Index pages

Every `index.md` is a short page with Fumadocs frontmatter and one or two plain
sentences saying what belongs in the folder. Example — `handbook/product/epics/index.md`:

```markdown
---
title: EPICs
description: Every EPIC for {product-name}, with its status
---

No EPICs yet. The first one is added by `/pm-epic` once the PRD is written.

| EPIC | Status | Features |
|------|--------|----------|
```

Run `fumadocs-formatting` on each new page so the frontmatter and `meta.json` sidebar
entries are correct.

### `handbook/azdo-config.md`

```markdown
---
title: Board settings
description: Where {product-name} work items live in Azure DevOps
---

| Setting | Value |
|---------|-------|
| Organisation | {board-organization} |
| Project | {board-project} |
| Area path | {board-area-path} |
```

Board values left blank in Step 3 → write `Not set yet` in the Value column. Do not
save a row with an unfilled `{placeholder}`.

### `README.md`

```markdown
# {specs-repo}

The handbook for **{product-name}** — the PRD, EPICs, Features, technical specs, test
plans and deployment notes — and the settings the team's skills read.

| Folder | What is in it |
|--------|---------------|
| `handbook/product/` | PRD, EPICs, Features, releases |
| `handbook/engineering/` | Architecture, technical specs with their build plans, test plans, deployment notes |
| `.appse/skills-config.yaml` | Team settings — repo names, board, branches. No secrets |
| `planning/` | Planning Hub records |

Related repos: `{code-repo}` (product code) · `{docs-repo}` (customer documentation) ·
`{e2e-repo}` (end-to-end tests).
```

---

## Code repo — `{code-repo}`

`README.md` only, and only when the repo has none.

```markdown
# {code-repo}

The source code for **{product-name}**.

The stack, the folder layout and the patterns are decided in the architecture
baseline: `{specs-repo}/handbook/engineering/architecture/`. Nothing is built here
until that exists.

Related repos: `{specs-repo}` (handbook and specs) · `{docs-repo}` (customer
documentation) · `{e2e-repo}` (end-to-end tests).
```

No source folders, no build files, no `.gitignore` — the stack is not chosen yet.

---

## User docs repo — `{docs-repo}`

`README.md` only, and only when the repo has none.

```markdown
# {docs-repo}

The documentation customers read for **{product-name}**.

The docs site and its page layout are set up by the docs owner. Internal plans and
specs do not belong here — they live in `{specs-repo}`.

Related repos: `{code-repo}` (product code) · `{specs-repo}` (handbook and specs) ·
`{e2e-repo}` (end-to-end tests).
```

---

## E2E repo — `{e2e-repo}`

`README.md` only, and only when the repo has none.

```markdown
# {e2e-repo}

The end-to-end (Playwright) tests for **{product-name}**.

The test project, its fixtures and its page objects are set up by the QA lead. Test
plans and test cases are written first, in
`{specs-repo}/handbook/engineering/specs/{epic}/{feature}/tests/`.

Related repos: `{code-repo}` (product code) · `{specs-repo}` (handbook and specs) ·
`{docs-repo}` (customer documentation).
```
