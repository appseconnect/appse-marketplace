# design-setup — Initialize the Product Design Environment

First skill in the Design plugin. Clones the handbook repo, creates the **Design
role workspace file**, checks the design tool (Paper or Figma), and scaffolds design folders.

Read `conventions/workspace.md` (appse-core) for repo URLs and workspace rules.

---

## Constants

| Constant | Value |
|----------|-------|
| Workspace root | `%USERPROFILE%\repos\arise-workspace` |
| Workspace file | `%USERPROFILE%\repos\arise-workspace\ds-workspace.code-workspace` |
| Specs clone target | `%USERPROFILE%\repos\arise-workspace\arise-specs` |
| Specs repo URL | `https://insyncworld@dev.azure.com/insyncworld/APPSeCONNECT-Reimagine/_git/arise-specs` |
| Setup report | `%USERPROFILE%\repos\arise-workspace\setup\ds-env-{YYYY-MM-DD}.md` |
| Marketplace path | `%USERPROFILE%\.cursor\plugins\local\appse-marketplace` |
| Role plugin names | `appse-design` and `appse-product` |

**Workspace roots for Design:** `arise-specs` only.

---

## Workflow

### Step 1 — Load Config

- Load `AGENTS.md` and `conventions/workspace.md`.

### Step 2 — Workspace and Repository (pause before clone)

1. Create `%USERPROFILE%\repos\arise-workspace` and `setup/` if missing.

2. **Clone or pull `arise-specs`** (confirm first; stop on dirty tree).

3. **Write `ds-workspace.code-workspace`** (Design role only):

   ```json
   {
     "folders": [
       { "path": "<relative-or-absolute-path-to-arise-specs>", "name": "arise-specs" }
     ],
     "settings": {}
   }
   ```

4. **Open workspace** — branch by AI tool:

   **Cursor:** `cursor "$env:USERPROFILE\repos\arise-workspace\ds-workspace.code-workspace"`

   **Claude with VS Code:** **File → Open Workspace from File…** or `code "...ds-workspace.code-workspace"`

   **Claude Code:** open workspace file via `code` or manually.

5. **Verify** `arise-specs/handbook/guidelines/` is readable.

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
> - Made you a workspace file and opened it. Open `ds-workspace.code-workspace` from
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
>   Set up the prototype project once first → `/ds-prototype-init`.
> - Pair with a product manager on understanding users → `/pm-research`."

---

## What "done" looks like

- [ ] The design tools are installed and your app can see them.
- [ ] `ds-workspace.code-workspace` exists and is open.
- [ ] The handbook is downloaded and readable.
- [ ] The design folders exist, with nothing of yours overwritten.
- [ ] A note of the setup is saved.

---

## Output Rules

- Everything the user reads is plain English — `conventions/plain-english.md` (appse-core)
- Safe to run again — only create what is missing, and always ask before downloading
- Never merge Design folders into another role's workspace file
- Brand standards live in `handbook/guidelines/`
