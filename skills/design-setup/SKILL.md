---
name: design-setup
description: >
  One-step setup for the Product Designer on appse ai. Installs appse-core, appse-design (ds-design, ds-review, ds-prototype-init, ds-prototype) and appse-product (for /pm-research) for your AI tool
  (Cursor, Claude Code, or Claude with VS Code), then sets up the workspace — clones
  arise-specs and the prototype project (arise-prototype), adds them to arise-workspace.code-workspace and checks your design tool (Paper or Figma MCP — whichever arise-specs says the team uses).
  Run once per machine; run again any time to re-check a broken setup — it skips what is
  already done. Trigger on "setup design", "init design", "set up design environment", "design-setup", "install design plugins", or
  "get my environment ready".
---

# design-setup — Product Designer Setup

Entry skill from [appse-marketplace](https://github.com/appseconnect/appse-marketplace).

## Required plugins

`appse-core` + `appse-design` + `appse-product`

- `appse-design` — `/ds-design` (design a feature), `/ds-review` (check a design), `/ds-prototype-init` (set up the team's prototype project) and `/ds-prototype` (build a design as a clickable prototype with mock data).
- `appse-product` — designers pair on `/pm-research` and run the feasibility "design check" in `/pm-feature`.

## Workflow

0. **Already installed?** If both `appse-design` and `appse-product` skills are available, skip to step 5 — this run re-checks the workspace.
1. Read `skills/references/ai-tool-plugin-install.md`.
2. Ask which tool they are using. Never guess:

   > "Which app are you working in? The install steps are different for each one.
   >
   > - **Cursor**
   > - **Claude Code** (the command line)
   > - **Claude with VS Code**"

3. **Install plugins** for **`appse-design`** and **`appse-product`** — both, one after the other. If one is already installed, install only the other:
   - **Cursor** → `marketplace-plugin-install.md` Phases 1–4
   - **Claude Code** or **Claude with VS Code** → `/plugin` commands in `ai-tool-plugin-install.md`
4. On Cursor, a first-time install needs a restart before the new skills appear. Stop and say so:

   > "The design tools are downloaded, but Cursor has to restart before it can see
   > them. Open the command palette and run **Developer: Reload Window**. When it
   > comes back, run `/design-setup` again and I will pick up where we left off."

5. Set up the workspace — follow `references/workspace.md` from its first step. Pass the tool choice along.

## What "done" looks like

- [ ] You told me which app you are using — I never assume it.
- [ ] `appse-core`, `appse-design` and `appse-product` are installed.
- [ ] Your workspace is set up (`references/workspace.md`) — or you have been told clearly that a
      restart is needed and what to run next.

## Output Rules

- Everything the user reads is plain English — `conventions/plain-english.md` (appse-core)
- This is often someone's first contact with appse ai. Assume no prior knowledge
- Say what each step is doing and roughly how long it takes
- When something fails, say what to try next — never leave them at an error message
