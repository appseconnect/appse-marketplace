# design-setup — Initialize the Product Design Environment

First skill in the Design plugin. Clones the handbook repo and the prototype project, adds the Design repos to the
**shared workspace file** (`arise-workspace.code-workspace`), checks the design tool (Paper or Figma), and scaffolds design folders.

Read `conventions/workspace.md` (appse-core) for repo URLs and workspace rules.

---

## Constants

| Constant | Value |
|----------|-------|
| Workspace root | `%USERPROFILE%\repos\arise-workspace` |
| Workspace file | `%USERPROFILE%\repos\arise-workspace\arise-workspace.code-workspace` |
| Specs clone target | `%USERPROFILE%\repos\arise-workspace\arise-specs` |
| Specs repo URL | `https://insyncworld@dev.azure.com/insyncworld/APPSeCONNECT-Reimagine/_git/arise-specs` |
| Prototype clone target | `%USERPROFILE%\repos\arise-workspace\{prototype.repo}` — beside `arise-specs`, always |
| Prototype repo URL | `https://insyncworld@dev.azure.com/insyncworld/APPSeCONNECT-Reimagine/_git/arise-prototype` — for `arise-prototype` only |
| Setup report | `%USERPROFILE%\repos\arise-workspace\setup\ds-env-{YYYY-MM-DD}.md` |
| Marketplace path | `%USERPROFILE%\.cursor\plugins\local\appse-marketplace` |
| Role plugin names | `appse-design` and `appse-product` |

**Repos Design adds to the workspace:** `arise-specs`, and the team's prototype project
(`arise-prototype`) — the folder `prototype.repo` names in `arise-specs/.appse/skills-config.yaml`.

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

### Step 2 — Workspace and Repository (pause before clone)

1. Create `%USERPROFILE%\repos\arise-workspace` and `setup/` if missing.

2. **Clone or pull `arise-specs`** (confirm first; stop on dirty tree).

3. **Find the prototype project.** Read `arise-specs/.appse/skills-config.yaml` →
   `prototype.repo`. It is a folder name, beside `arise-specs`.

   | Found | Do |
   |---|---|
   | Set, and the folder is there | Ask to pull (stop on a dirty tree). It goes in the workspace |
   | Set to `arise-prototype`, folder missing | Confirm, then clone it from the Prototype repo URL, beside `arise-specs` |
   | Set to another name, folder missing | Ask for its git URL, confirm, then clone it beside `arise-specs`. No URL → leave it out and say so |
   | Not set | Leave it out. Say: "The team has no prototype project yet — `/ds-prototype-init` sets one up and adds it to your workspace." |

   A prototype project that is missing is a warning, never a stop. Never create one
   here, and never write the `prototype` block — `/ds-prototype-init` does both.

4. **Add the Design repos to `arise-workspace.code-workspace`** — follow **Writing the workspace file** in
   `conventions/workspace.md`. Design adds `arise-specs` and the prototype project from the step above. Add only what is missing; never remove or
   change a folder that is already there. No file yet → create it with these folders:

   ```json
   {
     "folders": [
       { "path": "<relative-or-absolute-path-to-arise-specs>", "name": "arise-specs" },
       { "path": "<relative-path-to-prototype-project>", "name": "{prototype.repo}" }
     ],
     "settings": {}
   }
   ```

5. **Open workspace** — branch by AI tool:

   **Cursor:** `cursor "$env:USERPROFILE\repos\arise-workspace\arise-workspace.code-workspace"`

   **Claude with VS Code:** **File → Open Workspace from File…** or `code "...arise-workspace.code-workspace"`

   **Claude Code:** open workspace file via `code` or manually.

6. **Verify** `arise-specs/handbook/guidelines/` is readable.

### Step 3 — Validate Design Tooling (MCP)

Check the tool the team uses, not every tool. Read `arise-specs/.appse/skills-config.yaml` → `design.tool`.

| `design.tool` | Check | Not connected |
|---|---|---|
| `paper` | Paper MCP — `get_basic_info` returns the open file | Warn: "Open the Paper desktop app with a file open. Not installed → get it from paper.design, then turn on its MCP server for your AI tool." |
| `figma` | Figma MCP — `whoami` returns the signed-in user | Warn, link connector settings |
| empty, or no `design` block | Check both. Report which are connected | Say: "arise-specs does not say which design tool the team uses yet. `/ds-design` asks once and saves it." |

A tool that is not connected is a warning, never a stop — the rest of setup goes on.
Never write the `design` block here; `/ds-design` does that, after asking.

### Step 4 — Confirm Brand Standards

- `handbook/guidelines/` holds appse ai brand standards.
- Absent → flag for PM/Design lead.

### Step 5 — Scaffold Design Folders

Idempotent:

```
handbook/design/
├── research/
├── flows/
├── wireframes/
├── design-system/
└── handoffs/
```

### Step 6 — Report

Save `setup/ds-env-{YYYY-MM-DD}.md`:

> "You are set up. Here is what I did:
>
> - Downloaded the handbook, `arise-specs`, where the plans and design notes live.
> - The prototype project: {downloaded `{prototype.repo}` / already here / not set up yet —
>   `/ds-prototype-init` does that}.
> - {Made you a workspace file / Added {the handbook / the handbook and the prototype project} to your workspace file} and opened it. Open `arise-workspace.code-workspace` from
>   now on.
> - The team's design tool: {Paper · Figma · not set yet} — {connected / not connected, and why}.
> - Found the brand guidelines: {yes, at {path} / not yet — worth adding}.
> - Created the design folders. Nothing of yours was overwritten.
>
> I saved a note of all this at `{report-path}`.
>
> **Where to start.**
> - Design a feature → `/ds-design {epic}/{feature}`. It works out the flow first, then
>   draws the screens in {Paper · Figma}.
> - Check a design before anyone builds from it → `/ds-review {epic}/{feature}`.
> - Build a design as a clickable prototype with mock data → `/ds-prototype {epic}/{feature}`.
>   {Only when it is not set up yet: Set up the prototype project once first → `/ds-prototype-init`.}
> - Pair with a product manager on understanding users → `/pm-research`."

---

## What "done" looks like

- [ ] The design tools are installed and your app can see them.
- [ ] `arise-workspace.code-workspace` exists and is open.
- [ ] The handbook is downloaded and readable.
- [ ] The prototype project is downloaded and in the workspace — or you have been told it is not set up yet.
- [ ] The design folders exist, with nothing of yours overwritten.
- [ ] A note of the setup is saved.

---

## Output Rules

- Everything the user reads is plain English — `conventions/plain-english.md` (appse-core)
- Safe to run again — only create what is missing, and always ask before downloading
- Only add Design repos to `arise-workspace.code-workspace` — never remove or change a folder another role added
- The prototype project is only downloaded and added to the workspace here — never created, changed or pushed
- Brand standards live in `handbook/guidelines/`
