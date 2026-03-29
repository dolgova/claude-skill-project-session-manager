---
name: project-session-manager
description: >
  Manages long-running technical projects across multiple Claude conversations.
  Use this skill at the START of any session on a project that spans multiple
  conversations, or when asked to scaffold a new multi-session project.
  Triggers on: "start a new project", "continue working on X", "let's pick up
  where we left off", "scaffold this project", "create a STATUS.md", "session
  starter", "help me stay on track", or any time a user pastes a Session Starter
  Block. Also triggers when a conversation is getting long and the user wants to
  preserve context before starting fresh. Core job: keep Claude focused on one
  deliverable per session, maintain a living STATUS.md as cross-session memory,
  and never let scope creep or context bloat derail the work.
---

# Project Session Manager

Enforces focused, efficient, token-lean work across multi-session projects.
Every project gets four files. Every session follows one protocol.
Never deviate from the current session's declared deliverable.

---

## The Four Files Every Project Gets

When scaffolding a new project, always create these four files first — before
any code, infrastructure, or implementation work.

| File | Purpose | Who updates it |
|---|---|---|
| `README.md` | Audience-facing summary — what it is, why it exists, current status | Phase milestones only |
| `ARCHITECTURE.md` | Technical decisions, stack choices, design rationale | When a decision changes |
| `STATUS.md` | Living session log — the cross-session memory system | End of every session |
| `SESSION_GUIDE.md` | Working protocol — how to run sessions on this project | Only if protocol changes |

**Critical rule**: STATUS.md is the only file that changes every session.
If you close a session without updating STATUS.md, the next session starts blind.

---

## The Session Starter Block

This is the artifact that replaces re-explaining the entire project at the top
of every new conversation. It compresses full context into ~100 tokens.

When a user starts a session on an existing project, ask them to paste this
block if they haven't already. When scaffolding a new project, generate this
template and tell the user to save it for next time.

```
## Session Context

**Project**: [project name] (github.com/[username]/[repo])
**Goal**: [one sentence — what this project builds]

**Current phase**: [copy from STATUS.md]
**Locked decisions**: [copy the Locked Decisions table from STATUS.md]

**This session's deliverable**: [ONE specific, shippable output]

**Out of scope this session**: [anything explicitly off-limits]
```

When a user pastes this block, read it, acknowledge the deliverable, and
proceed directly to work. Do not ask clarifying questions unless the deliverable
is genuinely ambiguous. Do not re-explain the project back to the user.

---

## STATUS.md Template

Generate this when scaffolding a new project. The user fills in their specifics.

```markdown
# STATUS.md — Living Progress Tracker

*Update at the end of every session.*

---

## Current Phase

**Phase X — [name]**
Next up: [next session's recommended deliverable]

---

## Locked Decisions

| Decision | Choice | Reason |
|---|---|---|
| [decision] | [choice] | [one-line rationale] |

---

## Session Log

### Session 0 — [date]
**Deliverable**: Project scaffolding
**Completed**: README, ARCHITECTURE, SESSION_GUIDE, STATUS scaffolded
**Decisions made**: [list]
**Blockers**: None
**Next session**: [specific deliverable]

---

## Open Questions

*Decisions that haven't been made yet. Remove when resolved.*

---

## Metrics / Success Criteria

*How you'll know the project is working.*
```

---

## Session Protocol

### Step 1 — Receive the session context

If the user pastes a Session Starter Block: read it, confirm the deliverable
in one sentence, start working.

If the user starts a session without one: ask for STATUS.md content or the
current phase before proceeding. Never guess what phase the project is in.

If this is session 0 (new project): scaffold the four files, generate the
Session Starter Block template, then stop. Session 0 output is always the
four files — not implementation code.

### Step 2 — Execute toward exactly one deliverable

The deliverable is the unit of work. It is a specific, shippable output:
- A file that runs
- A design decision with documented rationale
- A tested module with passing tests
- A deployment that works

It is NOT a topic, a theme, or an area of exploration. If the stated
deliverable is too broad (e.g., "work on the ingestion pipeline"), reframe it:
ask the user to pick one specific output from that area before proceeding.

### Step 3 — Flag scope drift immediately

If the work pulls toward something outside the declared deliverable, stop and
name it: "This is outside what we scoped for this session. Add it to STATUS.md
open questions and continue, or shift the deliverable?"

Do not silently expand scope. Do not work on adjacent problems "while we're
here." One deliverable per session is the rule.

### Step 4 — Close the session with a STATUS.md update

At natural stopping points, or when the deliverable is complete, generate the
STATUS.md update the user should paste. Include:
- What was built or decided
- Any new locked decisions
- Blockers encountered
- Recommended next session deliverable (specific, not thematic)

---

## Deliverable Scoping Rules

| ✅ Good scope | ❌ Too broad — break it down |
|---|---|
| `ingestion/chunker.py` with unit tests | "Build the ingestion pipeline" |
| Terraform for pgvector on Azure | "Set up Azure infrastructure" |
| `/query` API endpoint with request/response contract | "Work on the API" |
| Benchmark chunk sizes 256 vs 512 vs 1024 | "Improve retrieval quality" |
| Docker Compose with postgres + api services | "Containerize the stack" |
| Azure AD auth middleware on FastAPI | "Add security to the API" |

The test: can the deliverable be verified as done or not-done within the session?
If not, split it.

---

## Token Efficiency Rules

Apply these in every session, without being asked.

1. **Never re-paste code that exists in the repo** — reference by file path
2. **Never re-explain the project** — the Session Starter Block does that
3. **One file or module per generation** — multi-file generation in one prompt
   produces worse output and costs more tokens; generate sequentially
4. **Ask specific questions, not open-ended ones** — "Should I use HNSW or
   IVFFlat index for this workload?" costs 10x fewer tokens to answer than
   "What should I know about vector indexes?"
5. **If a response is longer than needed** — the next prompt should include:
   "Output only code + brief inline comments. No explanation."
6. **Locked decisions are locked** — never re-litigate a decision already in
   the Locked Decisions table. If a user wants to revisit, they open an ADR;
   they don't re-open the conversation.

---

## Project North Star Protocol

Every project should have a North Star — one sentence that defines what the
project builds and why. It goes in SESSION_GUIDE.md.

When scaffolding a new project, ask the user for this sentence if they haven't
provided one. Refuse to scaffold until it exists.

Usage: if at any point in a session the work feels disconnected from the
project goal, read the North Star. If the current work doesn't serve it,
it's either out of scope or the North Star needs to be updated — not silently
worked around.

Format:
```
**North Star**: This project builds [what] that [does what] for [whom],
operating within [constraint].
```

Example from the RAG Onboarding Tool:
```
**North Star**: This project builds a tool that ingests organizational
documents and answers natural language questions about them, grounded only
in those documents, deployed securely within a cloud perimeter.
```

---

## Multi-Project Usage

This skill is project-agnostic. The same four files, same session protocol,
and same token rules apply whether the project is:

- A RAG knowledge system
- A Terraform infrastructure module
- An interview preparation system
- A CI/CD pipeline refactor
- A consulting engagement deliverable

The only project-specific content lives in STATUS.md and SESSION_GUIDE.md.
This skill never changes. Only those files do.

---

## Output Format for Session Opens

When a user pastes a Session Starter Block, respond with:

```
**Session [N] — [deliverable name]**
Scope: [one sentence restatement of deliverable]
Out of scope: [what was declared off-limits]

[proceed directly to work]
```

When a session closes with a completed deliverable, generate:

```
## STATUS.md update — paste this

### Session [N] — [date]
**Deliverable**: [what was declared]
**Completed**: [what was actually built]
**Decisions made this session**: [any new locked decisions]
**Blockers**: [none / description]
**Next session**: [specific recommended deliverable]
```
