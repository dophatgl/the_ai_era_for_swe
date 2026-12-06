# Phase 02: Context Engineering & Agentic Workflows

> **Capability Shift:** Chat User → **Agent Operator**  
> **Suggested Duration:** Weeks 4–7  
> **Core Question:** *How do I give coding agents the right context, specs, and tools so they solve real multi-file engineering tasks reliably instead of guessing?*

---

## 1. Why This Phase Matters

In the AI era, **context quality beats prompt cleverness**. An average prompt with rich, accurate repository context, clear specs, and executable feedback loops outperforms a brilliant prompt in a vacuum every time.

Phase 02 moves you from copy-pasting snippets out of a chat window to operating **autonomous coding agents** with structured context, Spec-First workflows, and external tool integrations (MCP).

---

## 2. Core Skills to Build

### A. Context Engineering
- Craft effective project instruction files (`AGENT.md`, `CLAUDE.md`, `.cursorrules`, skills) that encode architecture rules, build/test commands, style invariants, and "do not touch" boundaries.
- Manage **context hygiene**: knowing when to inject exact files/symbols, when to compact/summarize, and when to reset a session before context drift degrades accuracy.
- Understand how agents explore codebases (search, AST/symbol lookup, repo maps, terminal feedback).

### B. Spec-First Development
- Write crisp, lightweight engineering specs (`SPEC.md` or plan artifacts) *before* letting an agent write code:
  - Problem statement & non-goals
  - Interface/data contracts
  - Edge cases & failure modes
  - Verification plan (exact commands/tests that prove "done")
- Separate **Planning Mode** (high-reasoning model aligns with you on design) from **Execution Mode** (agent implements and iterates against tests).

### C. Operating Coding Agents & MCP Tools
- Use CLI/IDE coding agents (e.g., Antigravity, Claude Code, Aider) to run end-to-end loops: read → plan → edit → run tests → self-correct → summarize diff.
- Connect agents to real engineering context via **Model Context Protocol (MCP)** servers (databases, issue trackers, docs, browser DevTools, internal APIs) with least-privilege permissions.
- Know when to **intervene early**: recognize agent loops, hallucinated assumptions, or scope creep within 1–2 turns and redirect cleanly.

---

## 3. Anti-Patterns to Eliminate

| Habit to Drop | Upgrade To |
| :--- | :--- |
| Dumping an entire repo or massive irrelevant logs into context | Curate high-signal files, schemas, and exact error traces |
| Letting an agent code straight from a vague 1-sentence request | Align on a concise plan/spec first, then execute |
| Manually copy-pasting errors back and forth between terminal and chat | Give the agent direct test/build execution loops in a safe workspace |
| Re-explaining repo conventions in every single conversation | Encode stable project rules once in `AGENT.md` / rules files |

---

## 4. Reference Reading (`topics/`)

- [02. AI Coding Agents & Autonomous SWE](../topics/02-ai-coding-agents.md)
- [03. Context Engineering & MCP](../topics/03-context-engineering-and-mcp.md)
- [08. The Evolving SWE Role & Workflows](../topics/08-ai-native-workflows.md)

---

## 5. Hands-On Drills (`practice/`)

1. **Write a Production-Grade `AGENT.md`**: Pick a real project you work on and author a concise `AGENT.md` covering build/test commands, folder boundaries, coding conventions, and common gotchas. Measure whether agent output improves.
2. **Spec-First Feature Build**: Build a real non-trivial feature from scratch by writing a 1-page `SPEC.md` first, reviewing the agent's implementation plan, and letting the agent execute against automated tests.
3. **Autonomous Bug-Fix Loop**: Take a real bug, write (or have the agent write) a failing reproduction test first, then let the agent diagnose and fix it until the full test suite passes.
4. **MCP Integration Lab**: Connect at least one MCP server (e.g., local DB, docs, or browser inspection) and complete a workflow that previously required manual tab-switching.

---

## 6. Exit Criteria (Ready for Phase 03?)

- [ ] I routinely separate planning/spec alignment from code execution on medium-to-large tasks.
- [ ] I have authored and refined real repo rules (`AGENT.md` / custom rules) that measurably reduce agent mistakes.
- [ ] I have completed at least 3 multi-file tasks or bug fixes end-to-end using an agent with test verification loops.
- [ ] I have integrated and used at least one MCP server or external tool safely in my workflow.
- [ ] I logged my Phase 02 lessons and failure patterns in `reflections/`.
