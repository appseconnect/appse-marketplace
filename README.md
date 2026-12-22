# appse-marketplace

Plugin catalog for **appse ai** — the single entry point for installing all role-based plugins across Claude Code and Cursor.

## What this repo is

This repo publishes the **marketplace manifest** (`.cursor-plugin/marketplace.json`) and **role setup skills** (`pm-setup`, `eng-setup`, …) that install plugins from the catalog and chain into each role's `{role}-setup` skill. Individual skill libraries live in the plugin repos under [appseconnect](https://github.com/appseconnect/).


| File                              | Platform    |
| --------------------------------- | ----------- |
| `.claude-plugin/marketplace.json` | Claude Code |
| `.cursor-plugin/marketplace.json` | Cursor catalog |
| `.claude-plugin/marketplace.json` | Claude Code / Claude with VS Code |
| `.cursor-plugin/plugin.json`      | Cursor bootstrap plugin |
| `skills/{role}-setup/SKILL.md`    | Role bootstrap — asks AI tool, installs plugins, sets up the workspace |
| `skills/references/ai-tool-plugin-install.md` | Shared install branching (Cursor / Claude Code / Claude with VS Code) |


Both manifests list the same plugins and stay in sync.

## Plugins


| Plugin              | Repo                                                                   | Description                                              |
| ------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------- |
| `appse-core`        | [appse-core](https://github.com/appseconnect/appse-core)               | Conventions, paths, gates, AzDO, **fumadocs-formatting** |
| `appse-product`     | [appse-product](https://github.com/appseconnect/appse-product)         | PM skills — planning hub + roadmap, discovery, PRD, EPIC, Feature, launch |
| `appse-engineering` | [appse-engineering](https://github.com/appseconnect/appse-engineering) | Engineering skills — spec, build, run, review, PR        |
| `appse-architecture` | [appse-architecture](https://github.com/appseconnect/appse-architecture) | Architecture — baseline, decisions, Gate 1 (architects; owners save) |
| `appse-quality`     | [appse-quality](https://github.com/appseconnect/appse-quality)         | QA skills — test, deploy, E2E, review                    |
| `appse-devops`      | [appse-devops](https://github.com/appseconnect/appse-devops)           | DevOps skills — deploy spec, build/publish, K8s          |
| `appse-design`      | [appse-design](https://github.com/appseconnect/appse-design)           | Product Design — design a feature in Paper or Figma, check it against the design system, build it as a clickable prototype with mock data |
| `appse-appdev`      | [appse-appdev](https://github.com/appseconnect/appse-appdev)           | App development — create apps (connectors): actions, triggers, tools |


Every role plugin requires `appse-core` — except **`appse-appdev`**, which is standalone
(direct install, no core; app development against a local Docker appse ai stack). The
marketplace ships one **`{role}-setup`** skill per role: it asks your AI tool, installs core + role plugin, then sets up the workspace — one command.

| Role | Setup skill |
|------|-------------|
| Product Manager | `/pm-setup` |
| Product Designer | `/design-setup` |
| Product Engineer | `/eng-setup` |
| Architect | `/arch-setup` *(senior developers run `/eng-setup` too)* |
| Quality Engineer | `/qa-setup` |
| DevOps Engineer | `/ops-setup` |
| App Developer | `/app-setup` |

### Adding a product to the platform

One platform can hold several products — for appse ai: **Workflow**,
**MCP Server Management** and **AI Agents**. Each has its own PRD → EPICs → Features,
architecture, specs, tests and deployment notes, in its own folder of `arise-specs`.
Its code can be a folder of a shared repo or a repo of its own.

```text
/product-init add a product
```

No repos or workspaces are created — the product gets a docs folder
(`handbook/products/{product}/`) and one entry in the team settings. Every skill then
works out which product a piece of work belongs to before it reads or writes. Rules:
`appse-core/conventions/products.md`.

### Starting a new product line

`/product-init` sets up **one product**, where `/{role}-setup` sets up **one person**.
The product owner runs it once, before anyone runs a role setup for the new product.

It asks for the product name and its four repos, checks each one can be reached, sets
up the specs repo and writes `{slug}-workspace.code-workspace`. It never creates a repo
or a board project on the server.

| Repo | Holds | Default name |
|------|-------|--------------|
| `code` | The product's source code | `{slug}` |
| `specs` | Handbook + `.appse/skills-config.yaml` (the `product` block) | `{slug}-specs` |
| `docs` | The documentation customers read | `{slug}-docs` |
| `e2e` | The end-to-end (Playwright) test suite | `{slug}-e2e` |

**Known limit:** the role and pipeline skills do not read the `product` block yet —
they still use the first product's repo names (`arise`, `arise-specs`, `arise-e2e`).
`product-init` prepares the environment; the skills must be updated before a team can
run the pipeline on a second product.

## Skill availability


| Plugin              | Skills in repo | Notes                                               |
| ------------------- | -------------- | --------------------------------------------------- |
| `appse-product`     | **11**         | Full PM workflow incl. competitor landscape, post-ship handoff + insights; `pm-plan` = accepted tickets → problems, initiatives, roadmap |
| `appse-engineering` | **8**          | Includes `eng-run` (local dev loop)              |
| `appse-architecture` | **3**         | `arch-design`, `arch-decision`, `arch-review` |
| `appse-devops`      | **4**          | `ops-deploy` = post–Gate 4 Kubernetes or Compose files; not daily dev; `ops-cost-review` = monthly Azure FinOps |
| `appse-quality`     | **6**          | Includes `qa-env`                                |
| `appse-design`      | **4**          | `ds-design` (UX, then UI in Paper or Figma), `ds-review` (read-only design check), `ds-prototype-init` (set up the team's prototype project), `ds-prototype` (build a design as a clickable Next.js prototype with mock data) — setup is `design-setup` in the marketplace |
| `appse-appdev`      | **5**          | `app-create`/`app-action`/`app-trigger`/`app-tools`/`app-pr-review` — setup is `app-setup` in the marketplace |


**P1 handoff chain:** `pm-board` (hand off) → Engineering → `ops-build` → `qa-env` → QA.

**Validation (2026-06-18):** Static pipeline audit ✅ with conditions — see `appse-core/validation/2026-06-18-pipeline-audit.md`. Live pilot pending.

## Workflows

### Product Manager

Install `appse-product`, then run skills in order. Each step gates the next.
Pipeline: **PRD → EPIC → Feature → branch → build → release** — stories live inline
in the Feature doc, never as their own doc or branch.

```text
/pm-setup                  bootstrap env (use /pm-setup first on fresh Cursor install)
   │
/pm-plan                   accepted Zoho tickets → problems, initiatives, roadmap (Now / Next / Later)
   │ pick a Now problem
/pm-research         (with Designer) validate → JTBD + evidence
   │ problem validated
/pm-brainstorm            explore options → recommend one direction
   │                        (any time: /pm-competitor — landscape, profiles, battle questions)
   │ direction chosen
/pm-prd                   define the product/solution (assigns P / SP IDs)
   │
/pm-epic                  EPIC doc — lists its features (sets EPIC slug)
   │
/pm-feature               Feature doc, stories inline (sets feature slug)
   │
/worktree-start         branch: EPIC (T1) or {epic}/{feature} (T3)
   │
/pm-board          (optional) EPIC → Feature (stories inline) → Azure DevOps
/pm-board hand off         (optional) [pm-to-eng] move backlog → Engineering
   └──────────────────────────────────────► HANDOFF to Engineering

   pre-ship:
   /pm-launch-plan         launch plan + release record (product/releases/{version}.md)

   post-ship (continuous):
   /pm-marketing-handoff   single doc for marketing (after ship)
   /pm-usage       Clarity friction/drop-off analysis
   /pm-value       value proposition canvas — per persona: jobs, pains and pain relievers, gains and gain creators (Live · Coming · Gap)
```

### Product Designer

Run `/design-setup` — it installs `appse-core` + `appse-design` + `appse-product` (for `/pm-research`). The design tool is Paper or Figma, set once in `arise-specs/.appse/skills-config.yaml` → `design.tool`. The prototype project is named in the same file → `prototype.repo`.

```text
/design-setup                  bootstrap design env (Paper or Figma, brand)
   │
   pairs on /pm-research   research plan + synthesis
   │
   /ds-design      flow, screens and states for one feature → drawn in Paper or Figma + design note
   │
   /ds-review      read-only check: feature coverage, states, design system, accessibility → dated review
   │
   /ds-prototype-init   once per team: use the prototype project you have, or create a new one
   │
   /ds-prototype   build the designed feature as a clickable Next.js prototype with mock data → prototype note
```

### App Developer

Install `appse-appdev` (standalone — no `appse-core`). Builds appse ai platform apps
(connectors) and their operations against a local Docker appse ai stack.

```text
/app-setup                 setup repos + Docker + local appse ai (docker compose)
   │
/app-create               scaffold a new app (connector): code, auth, category
   │
/app-action               author action operations (request/response)
/app-trigger              author trigger operations (polling / webhook)
/app-tools                expose operations as agent-callable AI tools
```

### Architect

Install `appse-architecture` (`/arch-setup`). Senior developers may install it too; only owners in `arise-specs/.appse/skills-config.yaml` save.

```text
/arch-setup               install + workspace (arise read-only, arise-specs)
/arch-design              platform baseline — once, then on change
   │ receives an Approved Feature
/arch-decision            EPIC fit check · ADR only when the test says so
   │
/arch-review ═══════════ GATE 1 ✅   (blocks eng-spec)
```

### Product Engineer

Install `appse-engineering`. Starts once the architect has passed Gate 1. Quality gates block the next stage until approved.

```text
/eng-setup                install + dev env (.NET, Node, Docker, repos)
/worktree-start           branch + folder for the Feature
   │ waits for GATE 1 (architect)
   │
/eng-spec                 tech spec (lite or full by scope)
   │
/eng-review-spec ═══════ GATE 2 ✅   (blocks eng-dev)
   │
/eng-dev                  code + unit tests + DECLARE env vars
/eng-run               run locally on Docker Desktop (dev loop)
   │
/eng-review-code ═══════ GATE 3 ✅   (blocks eng-pr)
   │
/eng-pr                   open Azure DevOps PR
   └──────────────────────────────────────► HANDOFF to Ops (build)
```

### DevOps Engineer — Build

Install `appse-devops`. Receives merged PR from Engineering. Produces verified image for QA.

```text
/ops-setup                 bootstrap ops env (kubectl, ACR, Key Vault)
   │ receives merged PR (feature branch)
/ops-build                verify build → image → push ACR :tag
                          → write handbook/engineering/deployments/image-map.json
   └──────────────────────────────────────► HANDOFF to Quality
```

Pre-QA build uses env vars declared in `eng-dev` (`{feature}-env.md`). Full `ops-plan` (Gate 4) runs before production deploy — see Parallel Windows.

### Quality Engineer

Install `appse-quality`. Test planning runs in parallel during eng-dev; deploy and E2E run after the image is built.

```text
/qa-setup                  bootstrap QA env (Playwright, Docker)
   │
   (parallel from spec, during eng-dev:)
/qa-plan                  test plan + coverage matrix
/qa-cases                  test cases
/qa-push            push to Azure DevOps Test Plans
   │ image now built
/qa-env {feature-id}   pull mapped image → Docker Desktop
/qa-e2e                   Playwright E2E against deployed build
   │
/qa-review ═════════════ GATE 4 ✅   (blocks production)
   └──────────────────────────────────────► HANDOFF to Ops (prod)
```

### DevOps Engineer — Production

Install `appse-devops`. Deploys the same verified image digest QA tested — no rebuild.

```text
/ops-deploy               deploy files for the mapped image — Kubernetes or Compose
                          (same verified digest QA tested)
   │
   ✔️ Shipped
```

### The Handoff Chain (cross-team)

```text
PM ──[pm-board hand off]──► ENGINEER ──[eng-pr merged]──► OPS(ops-build)
                                                              │
                                                     [image-map.json]
                                                              ▼
OPS(prod) ◄──[Gate 4 ✅]── QA ◄──[qa-env]── OPS(ops-build)
```

### The Contracts That Cross Teams

```text
Feature → Image map     ops-build writes · qa-env reads · ops-deploy reads
                        (handbook/engineering/deployments/image-map.json — digest required)
Env registry            eng-dev declares · ops-plan reconciles · all deploys read
Requirement ids          NOT a file — P/SP in the PRD, slugs = folder/file names,
                        status in each doc, Azure DevOps ids on the board
Branch context          NOT a file — every skill derives feature id, user slug and
                        PR target from `git branch --show-current`
                        (appse-core/conventions/branches.md → resolve-branch-context)
```

**Skills are independent.** No skill requires a file another skill produced in order
to resolve branch context, so each plugin works standalone in any repo or workspace.
`handbook/engineering/feature-branch-mapping.json` still exists as an *optional*
record for the AzDO work item id and PR history — read to enrich, never to decide,
and git wins any disagreement.

### Docker (three skills, three moments)


| Skill        | Moment                                   | Source                                        |
| ------------ | ---------------------------------------- | --------------------------------------------- |
| `eng-run` | Engineer dev loop (after `eng-dev`)      | Build from `arise` on user branch             |
| `qa-env`  | QA test (after `ops-build`)              | Pull mapped digest — no rebuild               |
| `ops-deploy` | Production (after Gate 4 + `ops-plan`) | Kubernetes or Compose files under `arise/deploy/` |


### The 4 Gates (who's blocked)


| Gate                | Owner    | Blocks            |
| ------------------- | -------- | ----------------- |
| 1 `arch-review`     | Engineer | `eng-spec`        |
| 2 `eng-review-spec` | Engineer | `eng-dev`         |
| 3 `eng-review-code` | Engineer | `eng-pr`          |
| 4 `qa-review`       | Quality  | production deploy |


### Parallel Windows (where teams overlap)

```text
Window 1   eng-dev ∥ qa-plan→qa-cases→qa-push      (both from approved spec)
Window 2   eng-review-code ∥ ops-plan prep (prod deploy spec — after Gate 4 path)
Window 3   qa-env→qa-e2e→qa-review ∥ ops-deploy prep     (both after image built)
```

## Install (Claude Code / Claude with VS Code)

Run **`/{role}-setup`** and choose your AI tool, or install manually:

```text
/plugin marketplace add appseconnect/appse-marketplace
/plugin install appse-core@appse
/plugin install appse-engineering@appse
```

Replace `appse-engineering` with the role plugin you need (`appse-product`, `appse-quality`, etc.).

## Install (Cursor)

**Marketplace-first** — clone the catalog, run a setup skill for your role, then workspace init.

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.cursor\plugins\local"
git clone https://github.com/appseconnect/appse-marketplace.git "$env:USERPROFILE\.cursor\plugins\local\appse-marketplace"
```

Restart Cursor (`Developer: Reload Window`), then run your role setup skill and choose **Cursor**:

| Role | Setup skill | Installs from manifest | Then runs |
|------|-------------|------------------------|-----------|
| Product Manager | `/pm-setup` | `appse-core` + `appse-product` | `pm-setup` |
| Product Designer | `/design-setup` | `appse-core` + `appse-design` + `appse-product` | `design-setup` |
| Product Engineer | `/eng-setup` | `appse-core` + `appse-engineering` | `eng-setup` |
| Architect | `/arch-setup` | `appse-core` + `appse-architecture` | `arch-setup` |
| Quality Engineer | `/qa-setup` | `appse-core` + `appse-quality` | `qa-setup` |
| DevOps Engineer | `/ops-setup` | `appse-core` + `appse-devops` | `ops-setup` |
| App Developer | `/app-setup` | `appse-appdev` (standalone) | `app-setup` |

Setup skills read `.cursor-plugin/marketplace.json` in this repo and git-clone each plugin — **no symlinks**. After a fresh plugin clone, reload Cursor and run the same setup skill again.

Full runbook: `handbook/playbooks/install-plugin.md` in `arise-specs`. Install rules: `skills/references/ai-tool-plugin-install.md` or `appse-core/conventions/plugin-install.md`.

## Update (Cursor)

When plugin skills or this catalog change on GitHub:

**Recommended:** re-run your role setup skill (`/pm-setup`, `/eng-setup`, …) — pulls marketplace, core, and role plugin.

**Manual pull** (clean working tree on each repo):

```powershell
$root = "$env:USERPROFILE\.cursor\plugins\local"
git -C "$root\appse-marketplace" pull origin main
git -C "$root\appse-core" pull origin main
git -C "$root\appse-product" pull origin main   # swap for your role plugin
```

| Role | Role plugin to pull |
|------|---------------------|
| Product Manager | `appse-product` |
| Product Designer | `appse-design` and `appse-product` |
| Product Engineer | `appse-engineering` |
| Architect | `appse-architecture` |
| Quality Engineer | `appse-quality` |
| DevOps Engineer | `appse-devops` |
| App Developer | `appse-appdev` |

Then **Developer: Reload Window**. See **Update existing install** in `skills/references/marketplace-plugin-install.md`.

## Update (Claude Code)

```text
/plugin marketplace update appse
/plugin install appse-core@appse
/plugin install appse-{role}@appse
```

## Path conventions

```
appse-marketplace/.cursor-plugin/marketplace.json   ← catalog (plugin URLs)
appse-marketplace/skills/{role}-setup/SKILL.md      ← role bootstrap entry
<plugin>/.cursor-plugin/plugin.json                 ← per-plugin manifest
<plugin>/skills/<skill-name>/SKILL.md               ← skill definitions
appse-core/skills/fumadocs-formatting/              ← handbook formatting (shared)
```

Handbook layout in `arise-specs`:


| Scope                   | Path                                                   |
| ----------------------- | ------------------------------------------------------ |
| PM (prd, epics, releases)           | `handbook/product/`                        |
| Engineering, QA, Ops    | `handbook/engineering/`                                |
| Shared                  | `handbook/playbooks/`, `guidelines/`, `azdo-config.md` |


Canonical table: `appse-core/conventions/paths.md`.

## One workspace, repos by role

Every `{role}-setup` skill uses **one** multi-root workspace file,
`arise-workspace.code-workspace`, under `%USERPROFILE%\repos\arise-workspace\`. Each setup
adds only its own role's repos to it and never removes a folder another role added, so
someone with two roles gets both sets of repos in the one file.


| Role        | Setup      | Workspace file                 | Repos                      |
| ----------- | ---------- | ------------------------------ | -------------------------- |
| PM          | `pm-setup`  | `arise-workspace.code-workspace`  | `arise-specs`              |
| Design      | `design-setup`  | `arise-workspace.code-workspace`  | `arise-specs`, `arise-prototype` |
| Engineering | `eng-setup` | `arise-workspace.code-workspace` | `arise-specs`, `arise`, `arise-prototype` (read only) |
| Architecture | `arch-setup` | `arise-workspace.code-workspace` | `arise-specs`, `arise`   |
| DevOps      | `ops-setup` | `arise-workspace.code-workspace` | `arise-specs`, `arise`     |
| Quality     | `qa-setup`  | `arise-workspace.code-workspace`  | `arise-specs`, `arise-e2e` |
| App Dev     | `app-setup` | `arise-workspace.code-workspace` | `appse-ai-community-apps`, `appse-ai-docs` |


Canonical rules: `appse-core/conventions/workspace.md`.

## Feature branches

Branch namespace prefix: **`appseai`** (not the repo name `arise`).


| Tier | Branch              | Pattern                             |
| ---- | ------------------- | ----------------------------------- |
| T1   | EPIC integration    | `appseai/feature/{epic}`            |
| T3   | Feature (under EPIC)| `appseai/feature/{epic}/{feature}`  |
| T2   | Developer           | `appseai/{user}/{feature-id}`       |

Branches are cut at EPIC or Feature level — never per story. `{feature-id}` is
`{epic}` or `{epic}/{feature}`, matching the EPIC and Feature docs.

`feature` is a reserved second segment — a user slug is never `feature`. That is what
makes any branch name parse unambiguously back into its tier.

**How many tiers is your choice, and `worktree-start` asks.** It checks origin first.
Feature branch already there → it says who else is on the feature and asks whether you
want your own branch off it. Not there → it creates the feature branch and gives you the
command to push it, so the rest of the team can pick it up. Two tiers (feature + user branch) is
the usual answer; one tier — the feature branch alone, worked on directly — suits solo,
short-lived, or documentation-only changes. Pass `tiers=1` or `tiers=2` to skip the
question in a scripted run.

No skill commits or pushes — it suggests the command and you run it. No suggested push
ever targets `main`.

PR at `eng-pr` is always **exactly one tier up**, derived from the branch name, never
read from a file: user → feature → EPIC → `main`. That last hop is the
final merge — `eng-pr` raises it only after confirming Gate 4, and never merges it.
AzDO is optional; when used, Epic/Feature titles carry a `[{feature-id}]` prefix — see `pm-board`.
Full rules: `appse-core/conventions/branches.md` · `appse-core/conventions/naming.md`.

## Adding a new plugin

1. Create the plugin repo with `.claude-plugin/plugin.json` (and `.cursor-plugin/plugin.json` for Cursor).
2. Add an entry to **both** marketplace manifests in this repo.
3. Ensure the new plugin declares `requires: appse-core` in its manifest.

---

Built by Samarendra Kishor Ghosh — VP Product Engineering — APPSeCONNECT | appse ai