# session-handoff-skill

A universal **session handoff skill** for AI coding agents — Claude Code and Codex.

Generates a structured end-of-session summary before `/clear`, so the next agent can pick up exactly where you left off.

---

## What it does

When you say **"收尾一下"** or **"session handoff"**, the agent produces a structured chat summary covering:

- What shipped this session (decisions + changed files with absolute paths)
- Key files the next agent should read first
- Running state (background processes, dev servers, open worktrees)
- Verification commands
- Deferred items and open questions
- One-line "Pick up here" for the next agent

Output is **chat only** — nothing is written to disk.

---

## Installation

### Claude Code

Copy `.claude/skills/session-handoff/` into your project root:

```
your-project/
  .claude/
    skills/
      session-handoff/
        SKILL.md    ← this file
```

Claude Code discovers skills automatically. The skill is active immediately — no config needed.

> `.claude/` is gitignored by default. This skill lives on disk only.

### Codex

Copy `.agents/skills/session-handoff/` into your project root:

```
your-project/
  .agents/
    skills/
      session-handoff/
        SKILL.md    ← this file
```

Codex scans `.agents/skills/` from the current directory up to the project root.

---

## Trigger phrases

| Language | Phrases |
|----------|---------|
| English | `session handoff`, `wrap up session`, `hand off`, `handoff summary`, `let's wrap up`, `summarize before I clear` |
| 中文 | `收尾一下`, `清掉之前先總結一下`, `會話交接` |

---

## Output structure

```
# Session Handoff — <one-line session theme>

## Where it started
## Decisions locked + what shipped
## Key files for next session
## Running state
## Verification
## Deferred + open questions
## Pick up here
```

Every section is always present. Sections with no content show `none`.

---

## Path detection logic

The skill follows a 4-layer hierarchy to avoid noisy filesystem scans:

| Layer | Source | Behavior |
|-------|--------|----------|
| A | Conversation text | Use directly — highest confidence |
| B | Tool call records | Files touched by tools this session, even if not mentioned |
| C | Convention paths (`plans/`, memory dir) | **Ask user before scanning** |
| D | Broad filesystem scan | Never — unless user explicitly requests |

This design came from a joint evaluation with Codex: auto-scanning finds files not touched this session and creates noise. The ask-first gate keeps the summary accurate.

---

## Customization for project-specific installs

If your project has fixed paths for plans and memory, hardcode them at the end of Step 1C in your local copy to skip the ask-first prompt:

```markdown
Project-specific paths (skip ask-first for these):
- Plans: /absolute/path/to/plans/
- Memory: /absolute/path/to/memory/
```

Hardcoded paths are more reliable — the ask-first logic exists only when paths are unknown.

---

## File structure

```
session-handoff-skill/
  .claude/
    skills/
      session-handoff/
        SKILL.md          # Claude Code version
  .agents/
    skills/
      session-handoff/
        SKILL.md          # Codex version (same logic, same structure)
  README.md
```

Both skill files are kept in sync. Minor differences exist only where tool names differ between Claude Code and Codex.

---

## Design notes

- The skill was designed and co-evaluated with Codex CLI (`codex exec`) before finalizing the path detection hierarchy.
- Based on the original [SKILL4.md session-handoff concept](https://github.com/baoyu/superpowers) adapted into a tool-agnostic, universal format.
- Follows the cross-tool setup architecture described in [tool-agnostic-setup](https://github.com/baoyu/tool-agnostic-setup-zh-TW).

---

## License

MIT
