# Role setup — When the Platform Has Several Products

Read by every `{role}-setup` workspace reference, straight after the specs repo is
downloaded. Rules: `conventions/products.md` (appse-core).

## Does this apply?

Read `{specs-repo}/.appse/skills-config.yaml`.

- **No `products` block** → the platform has one product. Skip this file and carry on
  with the role's steps exactly as written.
- **A `products` block** → follow the three changes below. Everything else in the
  role's steps stays the same.

## 1 — Ask which products

Ask once, listing the products by name from the settings:

> "appse ai has three products: **Workflow**, **MCP Server Management** and
> **AI Agents**. Which do you work on? Pick one or more, or say `all`."

Save the answer in the setup report. Never guess it from the person's role or team.

## 2 — Download the repos those products need

The role's own list of repos is the starting point. Change it this way:

| Role downloads code? | Repos |
|----------------------|-------|
| Yes — Engineering, Architecture, DevOps | The specs repo, plus every repo in `products[].code` for the chosen products, plus every repo in `platform.code` |
| No — Product, Design, Quality | No change — the role's own list |

- A repo already in the role's list is not added twice.
- A repo named in the settings that has no git address in `conventions/workspace.md`
  → ask for its address. Never guess one. No address → leave it out and say so.
- Same rules as always: confirm before `git clone`, stop on a dirty working tree.
- Every repo goes into the **one** workspace file. Never make a workspace per product.
- Running the setup again with more products only adds what is missing.

## 3 — Check and create folders per product

Wherever the role's steps say `handbook/product/` or `handbook/engineering/` — to
check a path can be read, or to create missing folders — do it for **each chosen
product**, and once for the shared tree:

| The steps say | Use |
|---------------|-----|
| `handbook/product/…` | `handbook/products/{product}/product/…` |
| `handbook/engineering/…` | `handbook/products/{product}/engineering/…` |
| `handbook/design/…` | `handbook/products/{product}/design/…` |
| The shared tree | `handbook/platform/…` — same folders |

`handbook/design-system/`, `handbook/playbooks/`, `handbook/guidelines/` and
`handbook/azdo-config.md` are shared and stay where they are.

- A product in the settings with no folder under `handbook/products/` → do **not**
  create it. Say it has not been added yet and that the product lead runs
  `/product-init add a product`.
- Only create a folder that is missing inside a product that already exists.

## In the report

Add one line: "Products: {names}", and for each code repo, which product it is for.
