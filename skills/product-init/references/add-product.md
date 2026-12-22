# product-init — Add a Product to an Existing Platform

Read by `product-init` when the user wants a new **product** inside a product line
that is already set up — for example adding **AI Agents** to appse ai, beside
**Workflow** and **MCP Server Management**.

A product is not a product line. It gets **no new repos and no new workspace**: it
gets its own folder tree in the specs repo and one entry in the team settings. Its
code may sit in a folder of a repo the platform already has, or in a repo of its own.

Rules: `conventions/products.md` (appse-core). If this file and that one disagree,
`conventions/products.md` wins — tell the user, and follow it.

---

## Outputs

| Output | Where |
|--------|-------|
| `platform` block (first run only) and one `products` entry | `{specs}/.appse/skills-config.yaml` |
| The product's handbook tree | `{specs}/handbook/products/{product}/…` — `repo-scaffold.md`, "A product's tree" |
| The shared tree (first run only) | `{specs}/handbook/platform/…` |
| Sidebar entries | `handbook/meta.json`, `handbook/products/meta.json` — `fumadocs-formatting` |
| Setup report | `{workspace-root}/setup/product-add-{product}-{YYYY-MM-DD}.md` |

Never written here: a repo, a workspace file, a board area, a Zoho category, or any
application code.

---

## Steps

### A1 — Find the platform

Read `{specs}/.appse/skills-config.yaml` from the specs repo in the open workspace.

- No specs repo, or no `product` block → this product line is not set up. Say so and
  offer the full `product-init` run instead.
- Specs repo has uncommitted changes → stop and show `git status`.
- Otherwise `git pull`, then create the branch
  `{branch-prefix}/setup/add-product-{product}` before writing anything. Never write
  on `main`.

### A2 — The product

Ask one question at a time, each with an example.

1. **Name** — "What is the product called, the way customers will see it? For
   example `AI Agents`."
2. **Short name** — propose a slug from the name (lowercase, hyphens: `AI Agents` →
   `ai-agents`) and let the user change it. Say that it becomes a folder name and a
   board tag, so it is hard to change later.

The slug must not be `platform`, `product`, `products` or `engineering`, and must not
match a product already in the settings or a folder already under
`handbook/products/`.

### A3 — Where its code lives

Ask, and offer the three shapes:

> "Where does the code for **AI Agents** live?
>
> 1. In a folder of a repo you already have — for example `arise`, folder `apps/ai-agents`
> 2. In its own repo — the whole repo is this product
> 3. Not decided yet — the architect will set it later"

- **A folder of an existing repo** → ask for the repo (list the product line's repos)
  and the folder. Check the folder exists in the local clone; when it does not, say so
  and ask whether to keep the answer anyway — the folder may not be created yet.
- **Its own repo** → ask for the name and git address, then check it with
  `git ls-remote`, exactly as in Step 4 of the main workflow. Never create a repo.
  Reachable → note that each `{role}-setup` will add it to the workspace file.
- **Not decided** → save `code: []`. Skills that need the code will ask.
- A product may have more than one entry. After the first, ask once: "Does it use any
  other repo or folder?"

Never guess a repo, a folder or an address.

### A4 — Shared code (first product only)

Only when the settings have no `platform` block yet:

> "Is there code that every product shares — for example sign-in, the design system
> or shared packages? Give me the repo and folder, or say `none`."

Save the answer as `platform.code`.

### A5 — Board and tickets (optional)

Each may be left blank; blank is saved as `""`.

1. **Area path** — "Does this product have its own area on the board? For example
   `{project}\{area}\AI Agents`. Leave blank to use the same area as the rest of the
   platform."
2. **Zoho category** — "Which Zoho Desk category do customers pick for this product's
   tickets? Leave blank if tickets are not split by product yet."

Never create an area path or a category — name who to ask.

### A6 — The first product: what happens to today's handbook

Only when the settings have no `products` block **and** `handbook/product/` or
`handbook/engineering/` already has content. Adding a second product changes the
layout for the first one too, so ask before going on:

> "Today the handbook has one product, at the top level. Once there are two, each
> product has its own folder. What is the product you already have called?"

Take its name and slug the same way as A2, and its code location as in A3. Then
explain the move and **do not run it**:

> "The docs you already have need to move into `handbook/products/{first-product}/`.
> That is a large change to the handbook, so I will give you the steps and you — or
> the product lead — run them on a branch. Until that is merged, the skills keep using
> the old layout."

List the steps from `conventions/products.md` → "Moving a single-product handbook to
products", with the exact `git mv` commands filled in. Stop here unless the user says
the move is done or asks to add the new product's folder anyway.

### A7 — Confirm before anything is written

> "Here is what I am about to add for **AI Agents**. Nothing has been written yet.
>
> | What | Value |
> |------|-------|
> | Short name | `ai-agents` |
> | Docs folder | `handbook/products/ai-agents/` |
> | Code | `arise` → `apps/ai-agents` |
> | Board area | Same as the platform |
> | Zoho category | Not set |
>
> I will work on the branch `appseai/setup/add-product-ai-agents` in `arise-specs`.
> No repo, board area or Zoho category is created.
>
> Shall I go ahead?"

### A8 — Write

1. Settings — from `conventions/references/skills-config.products.template.yaml`
   (appse-core):
   - No `platform` block → add it.
   - No `products` block → add it, with the first product (A6) first.
   - Add the new product at the end of `products`. Change nothing else in the file.
   - A product with this slug already there → show the difference and ask before
     changing any value.
2. Handbook — add the tree from `repo-scaffold.md`, "A product's tree", under
   `handbook/products/{product}/`. First run → also add `handbook/platform/` with the
   same tree. **Only add what is missing.**
3. Run `fumadocs-formatting` on every new page and on the `meta.json` files it lists.

### A9 — Save to the server (the person does it)

Same rule as Step 9 of the main workflow: show `git status --short`, give the
`add`, `commit` and two-sided `push` commands for the setup branch, and never run them.

### A10 — Report

Save `{workspace-root}/setup/product-add-{product}-{YYYY-MM-DD}.md` and print it:

> "**AI Agents is added to appse ai.** Here is what I did:
>
> - Added it to the team settings, with its code at `arise` → `apps/ai-agents`.
> - Added its docs folder: `handbook/products/ai-agents/`.
> - {First run: added the shared folder `handbook/platform/`.}
> - Not saved to the server yet — the files are on your machine, on the branch
>   `appseai/setup/add-product-ai-agents`.
> - Still to ask for: {board area / Zoho category / repo — who to ask, or "nothing"}.
>
> **What to do next, in this order:**
>
> 1. Get the branch reviewed and merged — the skills see the new product only once it
>    is on `main`.
> 2. Write the product's PRD → `/pm-prd` and say **AI Agents**.
> 3. Write what is specific to its architecture → `/arch-design`.
> 4. {Own repo: ask each person who works on it to run their role setup again, so the
>    repo is downloaded and added to the workspace.}"

---

## What "done" looks like

- [ ] The product name, short name and code location were confirmed by the user — never assumed.
- [ ] The settings have a `platform` block and a `products` entry with no unfilled `{placeholders}`.
- [ ] `handbook/products/{product}/` has the full tree; `handbook/platform/` exists.
- [ ] No existing doc was moved, overwritten or deleted — the move of the first product was given as steps.
- [ ] No repo, workspace file, board area or Zoho category was created.
- [ ] Everything is on a setup branch; nothing was committed or pushed by the skill.
