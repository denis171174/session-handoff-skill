---
name: session-handoff
description: Use when the user says "session handoff", "wrap up session", "hand off", "handoff summary", "let's wrap up", "summarize before I clear", "收尾一下", "清掉之前先總結一下", "會話交接", or any close equivalent. Generates a structured end-of-session summary so the user can /clear and start a new agent without losing context.
---

# Session Handoff

Generate a reusable end-of-session summary. The next agent should be able to pick up directly from this summary alone.

This is a **context handoff artifact**, not a status report. The reader is your future self, not a stakeholder.

---

## Step 1 — Collect state (in this order)

### A. Conversation evidence (primary source)
Scan the full conversation — not just the last few turns — for:
- Files explicitly mentioned as created or modified
- Decisions made and their rationale
- Plan files referenced by name or path
- Memory files written or updated
- Background processes started with `run_in_background` (shell IDs are critical)
- Questions asked but not yet answered

### B. Tool call records (secondary source)
Check this session's tool calls for files created, edited, or written by tools — even if not mentioned in conversation text. These are touched files and must appear in the summary.

### C. Standard convention paths (ask before checking)
If `plans/` or a memory directory was NOT mentioned in the conversation and NOT visible in tool calls, ask the user before scanning:

> 「本次對話中沒有提到 plans/ 或 memory 目錄，要我掃描一下確認有無新增內容嗎？」
> ("No plans/ or memory dir was mentioned this session — want me to scan for new files?")

Only scan if the user confirms. If scanning, limit to files modified within this session's timeframe.

### D. Never
- Do not broadly audit the filesystem without user confirmation.
- Do not include files that were not touched this session.
- Do not run `git log` or wide `Glob` scans to reconstruct history.

---

## Step 2 — Output (chat only, never write to file)

Use this exact structure every time. Write "none" for any section with no content — never omit a section.

```
# Session Handoff — <one sentence describing this session's theme>

## Where it started
<2–3 sentences: what the user originally needed, key constraints or framing that emerged>

## Decisions locked + what shipped
- <decision or change> — <reason, and location as absolute path if a file>
- ...

## Key files for next session
- `<absolute path>` — <why the next agent should read this first>
- Plan file: `<path>` (if a plan file drove this session)
- Memory files touched: `<path>` (if any)

## Running state
- Background processes: <shell ID + what it is + how to stop> — or "none"
- Dev servers / ports: <url + port> — or "none"
- Open worktrees / branches: <path> — or "none"

## Verification — how to confirm things still work
- `<command>` — <expected result>
- ...

## Deferred + open questions
- Deferred: <item> — <why it was deferred>
- Open: <question needing user input> — <context>

## Pick up here
<1–2 sentences: the most likely next action for the new agent>
```

---

## Hard rules

1. **Output to chat only.** Never write the handoff to a file. Never update memory from this skill.
2. **Never fabricate state.** If a section has nothing, write "none" — do not skip the section.
3. **Always use absolute paths.** The next agent's working directory may differ.
4. **If a plan file drove this session**, put it first in "Key files" so the next agent reads it before anything else.
5. **No emoji, no praise, no "great job" closings.** Concise and specific — paths, commands, shell IDs, decisions. Write like a senior engineer handing off at shift change.
6. **Background process IDs are critical.** Any `run_in_background` shell must appear in "Running state" with its stop command — otherwise the next agent cannot find it.
7. **Ask before scanning.** If paths are unknown from conversation + tool records, ask first. Do not scan silently.

---

## Anti-patterns — never do these

- Summarizing only the last 3 turns and calling it a handoff.
- Using relative paths.
- Skipping "Running state" because "nothing is running" — write "none".
- Writing the summary to `~/.claude/handoffs/` or any file.
- Adding a "what went well / what didn't" retro — this is not a retro.
- Recommending next steps beyond "Pick up here" — the new agent decides what comes next.

---

## Customization note (for project-specific installs)

If your project has known fixed paths (plans dir, memory dir), you can hardcode them in a local copy of this skill to skip the "ask before scanning" step. Hardcoded paths are more reliable — the ask-first logic exists only when paths are unknown.

Example override (add after Step 1C):
```
Project-specific paths (skip ask-first for these):
- Plans: <absolute path to plans dir>
- Memory: <absolute path to memory dir>
```
