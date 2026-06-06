# multiagent-dispatch

A Claude Code skill for **hands-off, multi-terminal investigations**.

You bring the questions. `multiagent-dispatch` handles everything around them: decomposition guidance, the file-based coordination protocol, scaffolding, launch instructions, a coordinator that loops until everyone's done, and a synthesis. The coordinator's polling interval is **auto-tuned to your project's actual size** — not a fixed guess.

Works in any git project. Nothing is hardcoded to a specific codebase, person, or domain.

---

## Why this instead of subagents?

Most multi-agent setups (Claude subagents, LangGraph, etc.) lock you into one model and one provider. `multiagent-dispatch` doesn't.

**Any agent can be a doer.** Because coordination happens through plain files — not API calls or shared memory — each terminal can run a completely different AI:

```
Terminal 1 (coordinator) — Claude Code     /dispatch
Terminal 2 (auth agent)  — Codex CLI       codex "Read prompt-1-auth.md and execute it."
Terminal 3 (DB agent)    — Gemini CLI      gemini "Read prompt-2-db.md and execute it."
Terminal 4 (API agent)   — Claude Code     claude --dangerously-skip-permissions
```

Mix and match: use Gemini for long-context reads, Codex for overnight runs, Claude for reasoning-heavy tasks. Each agent brings its strengths to its piece of the investigation — something a single-model subagent system can't do.

**Automatic communication channels — no manual relay.** Agents don't need to share a context or even run the same model to communicate. The protocol builds the channels in:

- **Status board** (`BOARD.md`) — every agent's STATUS is visible in real time. The coordinator polls it automatically; you never check in manually.
- **@-tag routing** — if agent 2 needs something from agent 3, it writes `@agent-3: does X apply here?` in its own report. The coordinator picks it up on the next sweep and posts it to the board. Agent 3 sees it and answers in its own report. Zero human relay.
- **STATUS headers** — each report's first line is `STATUS: IN_PROGRESS | DONE`. Completion is detected automatically — the coordinator synthesizes the moment all agents are done.

**vs. Claude subagents:**

| | multiagent-dispatch | Claude subagents |
|---|---|---|
| Agent variety | Any CLI (Claude, Codex, Gemini, Cursor…) | Claude only |
| Communication | File-based, automatic via coordinator | Shared context in one session |
| Context isolation | Full — each terminal is independent | Partial — subagents share parent context |
| Overnight / unattended | Yes — each terminal runs independently | Depends on session staying open |
| Cost control | Route cheap tasks to cheaper models | Single model for everything |

---

## What it does

You open several terminals. Each runs one focused agent. The agents coordinate through files — no two agents write the same file, so parallel terminals never clobber each other. A coordinator loops in terminal 1, watches the status board, routes cross-agent questions, and when every agent reports `DONE`, writes a combined synthesis brief.

```
Terminal 1 — coordinator (CEO)     ← invoke /dispatch here
Terminal 2 — agent: "auth flows"
Terminal 3 — agent: "data model"
Terminal 4 — agent: "API surface"
```

Each agent gets: a focused question, a writable report file, and a protocol to read first. You get: one `_SYNTHESIS.md` that integrates everything.

---

## Install

**Personal (just you):**

```bash
mkdir -p ~/.claude/skills/dispatch
cp SKILL.md ~/.claude/skills/dispatch/SKILL.md
```

**Project-local (shared with your team via `.claude/`):**

```bash
mkdir -p .claude/skills/dispatch
cp SKILL.md .claude/skills/dispatch/SKILL.md
```

Once installed, `/dispatch` becomes available in any Claude Code session started in (or below) that directory.

---

## Usage walkthrough

### 1. Invoke

Open a Claude Code terminal in your project. Type:

```
/dispatch
```

Describe what you want investigated. Example: *"I want a thorough read of this codebase before the 2.0 launch — auth security, data model assumptions, API surface, and what's genuinely done vs in-progress."*

### 2. Decompose

The skill asks you to confirm the agent breakdown — how many agents, what each one focuses on, whether any do web research (they run longer). You can adjust before scaffolding.

### 3. Scaffold

The skill creates `.fleet/<run-name>/` in your current project:

```
.fleet/
  my-investigation/
    PROTOCOL.md              ← single-writer rules, every agent reads this first
    BOARD.md                 ← coordinator-owned status board
    prompt-coordinator.md    ← coordinator launch prompt
    prompt-1-auth.md         ← agent 1 launch prompt (you fill in your questions)
    prompt-2-datamodel.md    ← agent 2 launch prompt
    prompt-3-api.md          ← agent 3 launch prompt
    report-auth.md           ← agent 1 writes here (created empty)
    report-datamodel.md      ← agent 2 writes here
    report-api.md            ← agent 3 writes here
    _SYNTHESIS.md            ← coordinator writes here when all done
```

**You fill in the prompt files** — your project-specific questions, file paths, what to verify. The skill supplies the scaffolding and protocol text around them.

### 4. Launch

The skill emits one paste-line per terminal. Each terminal can be any agent:

```
Terminal 1 (coordinator): claude --dangerously-skip-permissions
  → Read .fleet/my-investigation/prompt-coordinator.md and execute it fully using the /loop skill.

Terminal 2: claude --dangerously-skip-permissions    # or: codex / gemini / cursor
  → Read .fleet/my-investigation/prompt-1-auth.md and execute it fully.

Terminal 3: claude --dangerously-skip-permissions    # or: codex / gemini / cursor
  → Read .fleet/my-investigation/prompt-2-datamodel.md and execute it fully.
```

Paste, walk away. The agents run hands-off.

### 5. Coordinate (auto)

The coordinator loops, reading STATUS headers from each report file. When an agent posts a question for another agent (`@auth: does the session token expire?`), the coordinator copies it to `BOARD.md`. Agents check the board and answer in their own reports.

When all reports read `STATUS: DONE`, the coordinator writes `_SYNTHESIS.md` and stops.

### 6. Read the synthesis

`_SYNTHESIS.md` contains:
- One decisive TL;DR sentence per agent stream
- Conflicts and cross-findings (where agents disagree or reinforce — usually the highest-value insight)
- A single recommended next-step sequence spanning all streams

---

## Dynamic loop interval

The coordinator's sweep interval is **computed from your project's size**, not hardcoded.

| Project size | Files / LOC | Expected per-agent time | Sweep interval | vs. naive 1200s |
|---|---|---|---|---|
| Small | <200 files or <20k LOC | ~5 min | **~100s** | 12× faster |
| Medium | 200–800 files or 20–80k LOC | ~10 min | **~200s** | 6× faster |
| Large | >800 files or >80k LOC | ~18 min | **270s** (cache ceiling) | 4× faster |

The **270s ceiling** is deliberate: Claude's prompt cache has a ~5-minute TTL. Sweeps under 270s keep the coordinator's context cached — faster and cheaper per sweep.

After the first calibration sweep (~90s), the coordinator adjusts from observed velocity. If agents are finishing faster than estimated, the interval tightens. If they're slow, it widens toward the heartbeat.

---

## The single-writer rule

This is the core invariant that prevents parallel terminals from clobbering each other:

> **Every file in the run folder has exactly one agent allowed to write it. Read freely. Write only your own file.**

The coordinator writes `BOARD.md` and `_SYNTHESIS.md`. Each investigator writes only their assigned `report-<slug>.md`. Cross-agent questions are routed through the board — never by writing into someone else's file.

---

## Skipping the coordinator

The coordinator is optional. If you skip it, the report files are still self-contained. When all agents finish, run synthesis manually from any session:

```
Read .fleet/<run-name>/prompt-coordinator.md and write the synthesis now.
All reports are DONE — skip the loop, go straight to _SYNTHESIS.md.
```

---

## License

MIT — see `LICENSE`.
