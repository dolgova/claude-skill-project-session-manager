# claude-skill-project-session-manager

A reusable Claude Code skill that enforces focused, token-efficient work across multi-session technical projects.

Solves three problems that kill momentum on long-running AI-assisted projects:

- **Context drift** — Claude forgets earlier decisions and re-litigates them
- **Token bloat** — re-explaining project context wastes time and budget every session
- **Scope creep** — long conversations invite tangents that pull work away from the current goal

---

## How It Works

The skill introduces a lightweight session protocol built around four artifacts and one repeatable habit.

**The four artifacts** (generated once at project start, live in the repo):

| File | Purpose |
|---|---|
| `README.md` | Audience-facing summary of the project |
| `ARCHITECTURE.md` | Technical decisions and design rationale |
| `STATUS.md` | Living session log — the cross-session memory system |
| `SESSION_GUIDE.md` | Working protocol specific to this project |

**The one habit** — paste a Session Starter Block at the top of every new conversation:

```
## Session Context

**Project**: my-project (github.com/username/my-project)
**Goal**: [one sentence — what this project builds]

**Current phase**: [copy from STATUS.md]
**Locked decisions**: [copy the Locked Decisions table from STATUS.md]

**This session's deliverable**: [ONE specific, shippable output]

**Out of scope this session**: [anything explicitly off-limits]
```

Claude reads this block, acknowledges the deliverable in one sentence, and starts working. No re-explanation. No warm-up. No re-litigating decisions already made.

At session end, Claude generates the STATUS.md update to paste — keeping the next session's starter block accurate.

---

## Installation

### Claude Code (recommended)

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/dolgova/claude-skill-project-session-manager \
  ~/.claude/skills/project-session-manager

# Or if your skills live elsewhere
git clone https://github.com/dolgova/claude-skill-project-session-manager \
  /path/to/your/skills/project-session-manager
```

The skill is discovered automatically by Claude Code when placed in the skills directory. No configuration required.

### Manual / Claude.ai Projects

Copy the contents of `skill/SKILL.md` into your Claude Project instructions, or paste it as a system prompt prefix.

### Verify installation

Start a new Claude Code session and say:

```
Scaffold a new project called "my-test-project" using the project-session-manager skill.
```

Claude should respond by generating the four project files and a Session Starter Block template — not by asking clarifying questions or writing code.

---

## Usage

### Starting a new project

```
Scaffold a new project: [project name]
North Star: [one sentence — what it builds, for whom, within what constraint]
```

Claude will generate the four files. Session 0 output is always the scaffold — never implementation code.

### Continuing an existing project

Paste the Session Starter Block (saved from last session or regenerated from STATUS.md) as your first message. Claude will confirm the deliverable and start working.

### Closing a session

When your deliverable is complete or you're stopping, say:

```
Close this session and generate the STATUS.md update.
```

Claude will output the update block ready to paste into STATUS.md, including the recommended next session deliverable.

---

## What the Skill Enforces

**One deliverable per session.** Not one topic — one specific, verifiable output. If the stated deliverable is too broad, Claude will ask you to narrow it before proceeding.

**Locked decisions stay locked.** Any decision recorded in the STATUS.md Locked Decisions table is treated as closed. Re-litigation requires opening an explicit ADR, not just asking again in a new session.

**Scope drift is named immediately.** If the work pulls toward something outside the declared deliverable, Claude flags it and asks whether to add it to open questions or shift the session scope.

**Token efficiency by default.** Code that exists in the repo is referenced by path, not re-pasted. Project context lives in the Session Starter Block, not in prose re-explanation. One file is generated at a time.

---

## Example Session Flow

**You** (new conversation):
```
## Session Context

**Project**: rag-onboarding-tool (github.com/dolgova/rag-onboarding-tool)
**Goal**: Private RAG system for DevOps role onboarding using organizational documents

**Current phase**: Phase 1 — Local prototype
**Locked decisions**: RAG over fine-tuning | pgvector | LlamaIndex | FastAPI | Azure OpenAI

**This session's deliverable**: ingestion/chunker.py — load a markdown file,
chunk at 512 tokens with 64-token overlap, print chunk count and first chunk

**Out of scope this session**: vector store integration, embedding, API layer
```

**Claude**:
```
Session 3 — chunker.py
Scope: chunking module that loads markdown, splits at 512/64, prints output
Out of scope: storage, embedding, API

[proceeds directly to write the file]
```

---

## Compatibility

Tested with Claude Code. Compatible with any Claude interface that supports system prompts or project instructions, including Claude.ai Projects.

---

## Repository Structure

```
.
├── README.md          ← You are here
├── skill/
│   └── SKILL.md       ← The skill file — install this
└── examples/
    ├── STATUS.md       ← Example STATUS.md for reference
    └── SESSION_GUIDE.md ← Example SESSION_GUIDE.md for reference
```

---

## Contributing

If you've used this on a project and found a failure mode or an improvement, open an issue or PR. The most useful contributions are specific — a scenario where the skill failed to enforce scope, or a token-efficiency rule that should be added.

---

*Author: Andrey Dolgov*
*github.com/dolgova*
