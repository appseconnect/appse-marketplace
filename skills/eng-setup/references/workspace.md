# eng-setup — Initialize the Engineering Environment

First skill in the Engineering plugin. Clones code + handbook repos and the prototype project (to read only), adds them to the
**shared workspace file** (`arise-workspace.code-workspace`), scaffolds folders, and validates toolchain.

Read `conventions/workspace.md` (appse-core) for repo URLs and workspace rules.

---

## Constants

| Constant | Value |
|----------|-------|
| Workspace root | `%USERPROFILE%\repos\arise-workspace` |
| Workspace file | `%USERPROFILE%\repos\arise-workspace\arise-workspace.code-workspace` |
| Specs clone target | `%USERPROFILE%\repos\arise-workspace\arise-specs` |
| Code clone target | `%USERPROFILE%\repos\arise-workspace\arise` |
| Specs repo URL | `https://insyncworld@dev.azure.com/insyncworld/APPSeCONNECT-Reimagine/_git/arise-specs` |
| Code repo URL | `https://insyncworld@dev.azure.com/insyncworld/APPSeCONNECT-Reimagine/_git/arise` |
| Setup report | `%USERPROFILE%\repos\arise-workspace\setup\eng-env-{YYYY-MM-DD}.md` |
| Prototype clone target | `%USERPROFILE%\repos\arise-workspace\{prototype.repo}` — beside `arise-specs`, always. **Read only** |
| Prototype repo URL | `https://insyncworld@dev.azure.com/insyncworld/APPSeCONNECT-Reimagine/_git/arise-prototype` — for `arise-prototype` only |
| Marketplace path | `%USERPROFILE%\.cursor\plugins\local\appse-marketplace` |
| Role plugin name | `appse-engineering` |

**Repos Engineering adds to the workspace:** `arise-specs`, `arise`, and the team's prototype
project (`arise-prototype`) — **to read only**. It is the folder `prototype.repo` names in
`arise-specs/.appse/skills-config.yaml`.

---

## Workflow

### Step 1 — Load Config

- Load `AGENTS.md` and `conventions/workspace.md`.

**Several products** — as soon as `arise-specs` is on this machine, read
`../../references/products-setup.md`. When the settings list more than one product, it
changes three things in the steps below: it asks which products you work on, it
decides which code repos are downloaded, and every `handbook/product/`,
`handbook/engineering/` or `handbook/design/` path is checked and created under each
product's own folder (`handbook/products/{product}/…`). One product → nothing changes.

### Step 2 — Workspace and Repositories (pause before clone)

1. Create `%USERPROFILE%\repos\arise-workspace` and `setup/` if missing.

2. For each repo (`arise-specs`, `arise`):

   | State | Action |
   |-------|--------|
   | Empty or missing | Confirm, then `git clone <url> <target>` |
   | Clean clone | Ask to pull |
   | Dirty working tree | Stop; surface `git status` |

   External clones are OK — reference their paths in the workspace file.

3. **Find the prototype project — to read only.** Read
   `arise-specs/.appse/skills-config.yaml` → `prototype.repo`. It is a folder name, beside
   `arise-specs`.

   | Found | Do |
   |---|---|
   | Set, and the folder is there | Ask to pull (stop on a dirty tree). It goes in the workspace |
   | Set to `arise-prototype`, folder missing | Confirm, then clone it from the Prototype repo URL, beside `arise-specs` |
   | Set to another name, folder missing | Ask for its git URL, confirm, then clone it. No URL → leave it out and say so |
   | Not set | Leave it out. Say the team has no prototype project yet — the designer sets it up with `/ds-prototype-init` |

   A missing prototype project is a warning, never a stop.

   **Engineering only reads the prototype.** `/eng-dev` reads its screens to build the
   real ones in `arise`. Never edit a file in it, never create a branch, commit or push
   there, and never run `/ds-prototype` against it from an engineering task. Something
   wrong in the prototype → tell the designer. Pulling the latest is the only git
   command that changes anything in it.

4. **Add the Engineering repos to `arise-workspace.code-workspace`** — follow **Writing the workspace file** in
   `conventions/workspace.md`. Engineering adds `arise-specs`, `arise` and the prototype project from the step above. Add only what is missing; never remove or
   change a folder that is already there. No file yet → create it with these folders:

   ```json
   {
     "folders": [
       { "path": "<path-to-arise-specs>", "name": "arise-specs" },
       { "path": "<path-to-arise>", "name": "arise" },
       { "path": "<relative-path-to-prototype-project>", "name": "{prototype.repo}" }
     ],
     "settings": {}
   }
   ```

5. **Open workspace** — branch by AI tool:

   **Cursor:** `cursor "$env:USERPROFILE\repos\arise-workspace\arise-workspace.code-workspace"`

   **Claude with VS Code:** **File → Open Workspace from File…** or `code "...arise-workspace.code-workspace"`

   **Claude Code:** open workspace file via `code` or manually.

6. **Verify** `arise-specs/handbook/product/` and `handbook/engineering/` paths readable.

### Step 3 — Validate Toolchain

```
dotnet --version      → expect .NET 8.x
node --version        → supported LTS
pnpm --version        → present
docker info           → Docker Desktop running
git --version         → present
```

Missing → warn with fix; continue.

### Step 4 — Validate MCP

- **Azure DevOps** — read project (used by `eng-pr`). Optional — warn if failing, never block.
- **Design tool — read only.** Read `arise-specs/.appse/skills-config.yaml` → `design.tool`
  and check that one tool, not every tool. Optional — warn if failing, never block.

  | `design.tool` | Check | Not connected |
  |---|---|---|
  | `paper` | Paper MCP — `get_basic_info` returns the open file | Warn: "Open the Paper desktop app with the team's file open, and turn on its MCP server for your AI tool. Without it, `/eng-dev` builds screens from the prototype and cannot check exact values against the design." |
  | `figma` | Figma MCP — `whoami` returns the signed-in user | Warn, link connector settings |
  | empty, or no `design` block | Skip | Say the team has not picked a design tool yet |

  Engineering only **reads** designs: screens, values, screenshots. Never draw, change, move,
  rename or delete anything in a design file, and never resolve or post a comment
  there. Something wrong in a design → tell the designer; it is fixed with
  `/ds-design`. Use only the reading tools — `get_*`, `find_*`, `list_*`, `export*` in
  Paper; `get_*` in Figma.

### Step 5 — Scaffold Engineering Folders

Idempotent:

```
handbook/engineering/
├── architecture/   (overview, stack, patterns, decisions/, reviews/, system-design/)
├── specs/          ({epic}/{feature}/ — spec.md, plan.md, reviews/, tests/; created per feature)
└── deployments/env/
```

`feature-branch-mapping.json` is **not** scaffolded. It is an optional record that
`worktree-start` / `eng-dev` create on first use if the engineer wants an AzDO and
PR-history trail. Branch context itself comes from git — see `resolve-branch-context`
in `conventions/branches.md` — so no skill needs this file to exist.

### Step 6 — Report

Save `setup/eng-env-{YYYY-MM-DD}.md`:

> "You are set up. Here is what I did:
>
> - Downloaded both repos: `arise` — the product code — and `arise-specs`, the
>   handbook where the plans and specs live.
> - {Made you a workspace file / Added both repos to your workspace file} and opened it. From now on, open
>   `arise-workspace.code-workspace` and both repos will be there together.
> - Checked your tools: .NET, Node, pnpm, git and Docker are {all there / mostly
>   there — {what is missing and how to get it}}.
> - Connected to Azure DevOps: {connected / not connected, and why}.
> - The prototype project: {downloaded `{prototype.repo}` / already here / not set up yet}.
>   It is there for you to read — the designer owns it, so nothing here changes it.
> - The team's design tool, {Paper · Figma · not set yet}: {connected / not connected,
>   and why}. You can look at designs through it, not change them.
> - Created the folders for architecture notes and specs. Nothing of yours was
>   overwritten.
>
> I saved a note of all this at `{report-path}`.
>
> **Where to start.** If the architecture for your feature has not been decided yet,
> ask an architect to run `/arch-decision`. If it has been signed off, write the technical spec →
> `/eng-spec`.
>
> One thing to know for later: after you have built something, `/eng-run` runs it
> on your own machine so you can click through it before anyone reviews it."

---

## What "done" looks like

- [ ] The engineering tools are installed and your app can see them.
- [ ] `arise-workspace.code-workspace` exists and is open.
- [ ] Both `arise` and `arise-specs` are downloaded and in the workspace.
- [ ] The prototype project is downloaded and in the workspace, to read only — or you have been told it is not set up yet.
- [ ] The design tool has been checked, and you have been told if it is not connected.
- [ ] Your tools have been checked, and you have been told about anything missing.
- [ ] A note of the setup is saved.

---

## Output Rules

- Everything the user reads is plain English — `conventions/plain-english.md` (appse-core)
- Safe to run again — only create what is missing, and always ask before downloading
- The prototype project and the design file are read only for Engineering — never edit, commit, push or draw in either
- Only add Engineering repos to `arise-workspace.code-workspace` — never remove or change a folder another role added
- If Docker is not running, say so plainly and say what it is needed for — it is not
  needed today, but it will be
