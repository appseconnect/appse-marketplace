---
name: product-init
description: >
  Sets up the environment for a brand-new product line (for example "appse kova") so the
  appse ai role skills can work on it. Run once per product by the person who owns the
  product line — not once per machine. Asks for the product name and its four repos
  (product code, specs, user docs, e2e tests), checks each repo can be reached, sets up
  the specs repo (handbook folders and `.appse/skills-config.yaml` with the `product`
  block), adds a README to the other three, and writes `{slug}-workspace.code-workspace`.
  Never creates a repo or a board project on the server — it checks, then tells you what
  to ask for. Safe to run again: it only adds what is missing. Also adds a product to a
  platform that is already set up (for example "AI Agents" beside "Workflow" in appse ai):
  no new repos — a docs folder of its own in the specs repo and one entry in the team
  settings, with where its code lives. Trigger on "product-init", "init a new product",
  "new product line", "set up a new product", "start a new product", "create the product
  environment", "add a product", "add a product to the platform", "new product in appse ai",
  "add AI Agents as a product", or "add a product to the skills". To set up one
  person's machine for an existing product, use the role skill instead (`/pm-setup`,
  `/eng-setup`, …).
---

# product-init — Set Up a New Product Line

Entry skill from [appse-marketplace](https://github.com/appseconnect/appse-marketplace).

`{role}-setup` gets **one person** ready to work on a product. `product-init` gets
**one product** ready to be worked on. Run it once, before anyone runs a role setup for
the new product.

## Two jobs — pick one first

| The user wants | What it is | Follow |
|----------------|------------|--------|
| A **new product line** — its own name, its own repos, its own team space (`appse kova`) | Four repos, a workspace, a full handbook | The workflow below |
| A **new product inside a platform that is already set up** — `AI Agents` beside `Workflow` in appse ai | No new repos. A docs folder of its own and one settings entry | [references/add-product.md](references/add-product.md) — and nothing below |

Not clear which → ask once:

> "Is this a new product inside **appse ai** — sharing its repos and board — or a
> separate product line with repos of its own?"

When the open workspace already has a specs repo with a `product` block, and the user
says "add a product", it is the second job.

## Required plugins

`appse-core` — for `conventions/paths.md`, `conventions/products.md`,
`conventions/workspace.md`, `conventions/plain-english.md` and the
`fumadocs-formatting` skill. Not installed → say
so and point to any `/{role}-setup`, which installs it. Do not continue without it.

## The four repos

Every product line has the same four repos. Names default from the product slug; the
user can change any of them.

| Key | What it holds | Default name | product-init writes |
|-----|---------------|--------------|---------------------|
| `code` | The product's source code | `{slug}` | `README.md` only |
| `specs` | The handbook — PRD, EPICs, Features, specs, test plans, deployment notes — and the team settings | `{slug}-specs` | The full layout in `references/repo-scaffold.md` |
| `docs` | The documentation customers read | `{slug}-docs` | `README.md` only |
| `e2e` | The end-to-end (Playwright) test suite | `{slug}-e2e` | `README.md` only |

Only the specs repo gets a full layout, because every skill depends on its shape. The
code, docs and e2e repos are shaped by the architect, the docs owner and the QA lead —
product-init never writes application code, a docs site or a test project.

## Outputs

| Output | Where |
|--------|-------|
| Team settings with the `product` block | `{specs}/.appse/skills-config.yaml` |
| Handbook folders and index pages | `{specs}/handbook/…` — `references/repo-scaffold.md` |
| A README in each repo that has none | `{code}/README.md`, `{docs}/README.md`, `{e2e}/README.md`, `{specs}/README.md` |
| Product workspace file | `{workspace-root}/{slug}-workspace.code-workspace` |
| Setup report | `{workspace-root}/setup/product-init-{YYYY-MM-DD}.md` |

`{workspace-root}` = `{slug}-workspace` inside the user's repos folder
(`%USERPROFILE%\repos` on Windows, `~/repos` on macOS and Linux).

## Workflow

### Step 1 — New product, or a re-check?

Ask for the product first:

> "What is the new product called? Write it the way customers will see it, like
> `appse kova`."

Then work out the slug: the last word of the name, lowercase, hyphens for spaces
(`appse kova` → `kova`). Show it and let the user change it:

> "I will use `kova` as the short name. It goes into repo names, folder names and
> branch names, so it is hard to change later. Keep `kova`, or type another?"

Rules for the name and slug:

- Brand names are written exactly as given. `appse ai` is always lowercase with a
  space; follow the same style for a sibling product unless the user says otherwise.
- The slug is lowercase letters, digits and hyphens only, and is not `arise`, `appse`
  or the slug of a product that already has a workspace folder on this machine.

If `{workspace-root}/{specs}/.appse/skills-config.yaml` already has a `product` block
with this slug, this is a **re-check**: read the values from it, skip Steps 2–3, and
go to Step 4 to find what is missing.

### Step 2 — The four repos

Show the defaults in one table and ask once:

> "Every product has four repos. Here is what I would call them:
>
> | What | Name |
> |------|------|
> | Product code | `kova` |
> | Specs and handbook | `kova-specs` |
> | Customer documentation | `kova-docs` |
> | End-to-end tests | `kova-e2e` |
>
> Keep these, or tell me which to change?"

Then ask for the address of each repo, one at a time, with an example:

> "What is the git address of `kova-specs`? It looks like
> `https://dev.azure.com/{organisation}/{project}/_git/kova-specs` or
> `https://github.com/{organisation}/kova-specs.git`. If it has not been created yet,
> say `not yet`."

Never guess an address, an organisation or a project name. `not yet` is a valid
answer for any repo except `specs` — without the specs repo there is nowhere to save
the settings, so stop and say what to ask for (Step 4, "not there").

### Step 3 — Board and tickets (optional)

Ask each as its own question. Every one may be left blank; a blank value is saved as
`""` and the skills that need it will ask later.

1. **Board** — the Azure DevOps organisation, project and area path the product's
   work items live under.
2. **Tickets** — the Zoho Desk department customers raise this product's tickets in.
3. **Branch prefix** — the first part of every feature branch. Default
   `appse{slug}` (`appsekova`), matching `appseai` on the first product.

### Step 4 — Check every repo

For each repo with an address, run `git ls-remote <address>` and sort it into one of
three states. Never create, rename or delete a repo on the server.

| State | How you know | What happens in Step 6 |
|-------|--------------|------------------------|
| **Ready, empty** | Reachable, no branches | Download it, add the files, first commit goes to `main` |
| **Ready, has content** | Reachable, has branches | Download it, add only what is missing, on a new branch |
| **Not there** | Not reachable, or the answer was `not yet` | Skipped. Recorded with `url: ""`. Listed in the report as something to ask for |

A repo that cannot be reached is not always missing — the user may not be signed in.
Say both, and let them choose:

> "I could not reach `kova-e2e`. Either it has not been created, or you are not
> signed in to that server. Shall I try again after you sign in, or carry on without
> it?"

### Step 5 — Confirm before anything is written

Show one summary and wait for an explicit yes:

> "Here is what I am about to set up for **appse kova**. Nothing has been written yet.
>
> | Repo | Address | State | What I will do |
> |------|---------|-------|----------------|
> | `kova-specs` | … | Ready, empty | Add the handbook folders and the team settings |
> | `kova` | … | Ready, has content | Add a README only if there is none |
> | `kova-docs` | … | Ready, empty | Add a README |
> | `kova-e2e` | — | Not there | Skip — ask your Azure DevOps admin to create it |
>
> Everything is downloaded into `~/repos/kova-workspace`. I will not send anything
> back to the server until you say so.
>
> Shall I go ahead?"

### Step 6 — Download and add the files

1. Create `{workspace-root}` and `{workspace-root}/setup/` if missing.
2. For each **Ready** repo: clone into `{workspace-root}/{repo-name}`. Already cloned
   and clean → `git pull`. Already cloned with uncommitted changes → stop for that
   repo and show `git status`.
3. **Ready, has content** → create the branch `{branch-prefix}/setup/product-init`
   before writing. **Ready, empty** → stay on `main`.
4. Add the files from `references/repo-scaffold.md`:
   - **Only add what is missing.** Never overwrite or edit a file that already exists.
     A file that exists but differs from the template is listed in the report as
     "left as it was".
   - Fill every `{placeholder}` from the answers in Steps 1–3. A file with an unfilled
     placeholder is not saved.
   - Run `fumadocs-formatting` on every new page under `{specs}/handbook/`.

### Step 7 — Write the team settings

Write `{specs}/.appse/skills-config.yaml` from `references/product-config.template.yaml`.

- File missing → create it with the `product` block. A new product line starts with
  one product and no `products` block — the single-product layout
  (`conventions/products.md`). A second product is added later with "add a product".
- File exists without a `product` block → add the block; change nothing else in the file.
- File exists with a `product` block → show the difference and ask before changing any
  value.
- Never write a password, a token, an API key or a person's email into this file.

### Step 8 — Write the product workspace file

Write `{workspace-root}/{slug}-workspace.code-workspace` with one root per **Ready**
repo, specs first, relative paths, `"name"` = repo name:

```json
{
  "folders": [
    { "path": "kova-specs", "name": "kova-specs" },
    { "path": "kova", "name": "kova" },
    { "path": "kova-docs", "name": "kova-docs" },
    { "path": "kova-e2e", "name": "kova-e2e" }
  ],
  "settings": {}
}
```

This is the one workspace file for the product. Each `{role}-setup` adds its role's
repos to this same file — it never writes a file of its own (`conventions/workspace.md`).

### Step 9 — Save to the server (the person does it)

**Never run `git commit` or `git push`, and never ask "shall I save them?".** Show what
changed in each repo (`git status --short`), then give the commands:

> "The files are on your machine only. I do not save anything to the server — run the
> commands below yourself, repo by repo.
>
> - `kova-specs` and `kova-docs` were empty, so this becomes their first version on
>   `main`.
> - `kova` already had work in it, so I put my change on its own branch,
>   `appsekova/setup/product-init`. Someone on the team reviews it before it joins
>   `main`."

Then list, per repo, the exact commands — `git -C <repo> add -A`,
`git -C <repo> commit -m "chore: set up {product name} with product-init"`, and
`git -C <repo> push -u origin {branch}:refs/heads/{branch}`. Leave everything
uncommitted and say so in the report.

Never suggest a push to `main` of a repo that already had content. Never suggest a
force-push.

### Step 10 — Report

Save `{workspace-root}/setup/product-init-{YYYY-MM-DD}.md` and print it:

> "**appse kova is set up.** Here is what I did:
>
> - {n} of 4 repos are ready: {list}. {Each missing repo, and who to ask to create it.}
> - Added the handbook folders and the team settings to `kova-specs`.
> - {Saved to the server / Not saved to the server yet — the files are on your machine.}
> - Made a workspace file: open `kova-workspace.code-workspace` to see every repo together.
> - Left these files as they were, because they already existed: {list, or "none"}.
>
> **What to do next, in this order:**
>
> 1. Write the product's PRD → `/pm-prd`
> 2. Write the architecture baseline — stack, patterns, system design → `/arch-design`
> 3. Ask each person on the team to run the setup for their role → `/pm-setup`,
>    `/eng-setup`, `/qa-setup`, …
>
> {The "Known limit" note below, while it still applies.}"

## Known limit — remove this section when it no longer applies

This limit is about a new **product line**. It does not apply to "add a product":
products inside one platform share the repos the skills already know, and the skills
find each product's folder through `conventions/products.md`.

The role and pipeline skills were written for the first product line. Many still use its
repo names (`arise`, `arise-specs`, `arise-e2e`), its Azure DevOps project and its
workspace folder directly, and do **not** read the `product` block yet.

Until a skill has been updated to read `product` from `skills-config.yaml`, it will
look for the first product's repos even inside a new product's workspace. Always end
the Step 10 report with:

> "One thing to know: most skills do not read these settings yet. Until they are
> updated, they will look for the first product's repos. Check with whoever maintains
> the skills before the team starts using them on appse kova."

## What "done" looks like

- [ ] The product name and short name were confirmed by the user — never assumed.
- [ ] All four repos were asked about, and each is either ready or listed as missing with who to ask.
- [ ] `{specs}/.appse/skills-config.yaml` has a `product` block with no unfilled `{placeholders}`.
- [ ] The specs repo has the handbook layout from `references/repo-scaffold.md`.
- [ ] No existing file was overwritten, and no repo or board project was created on the server.
- [ ] Nothing was committed or pushed by the skill — the person was given the commands.
- [ ] `{slug}-workspace.code-workspace` exists and the report is saved.

For "add a product", the checklist is at the end of
[references/add-product.md](references/add-product.md).

## Output Rules

- Everything the user reads is plain English — `conventions/plain-english.md` (appse-core)
- One question at a time, each with an example answer
- Safe to run again — only add what is missing
- Never create, rename or delete a repo, a branch on the server, or a board project
- Never write secrets or emails into `skills-config.yaml`
- Never write application code, a docs site or a test project — README only outside the specs repo
- Say what was saved, what was sent to the server, and what is still waiting on the user
