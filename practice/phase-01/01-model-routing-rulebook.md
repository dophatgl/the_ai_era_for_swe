# Phase 01 — Drill 1: Personal Model Routing Rulebook & Benchmark

> **Goal:** Build a concrete, tested personal rulebook for choosing the right model tier (Fast vs. Workhorse vs. Deep Reasoning) so you maximize code quality while protecting speed and quota.  
> **Related:** [Phase 01](../../phases/phase-01-ai-assisted-foundations.md) | [Q&A 01: Google AI Pro Models](../../questions/01_how_to_use_gemini_4_claude_and_gpt_in_google_ai_pro.md)

---

## 1. Personal Model Routing Rulebook (v1)

Use this decision table before starting any task:

| Engineering Task | Default Tier | Primary Model Choice | Escalate / Second Opinion When... |
| :--- | :--- | :--- | :--- |
| Inline edits, boilerplate, CRUD, docstrings, regex | **Fast / Utility** | Gemini 4 Hydrogen / fast tier | Generated logic touches tricky business rules |
| Single-service feature, refactoring, unit tests | **Workhorse** | Gemini 4 Neon / Claude Sonnet | Multi-module coupling or subtle state transitions appear |
| Architecture RFC, concurrency/race bugs, schema migrations, security review | **Deep Reasoning** | Gemini 4 Neon/Carbon (High) / Claude Opus | Always cross-check critical diffs with a second model family |
| Stuck on a bug after 2 failed attempts | **Fresh Thread + Model Switch** | Switch lab (Gemini ↔ Claude ↔ GPT) | Never keep looping in a polluted context |

### Hard Operating Rules
1. **One task = one thread.** Start fresh when switching features or bugs to prevent context rot.
2. **Plan heavy, execute light.** Use deep reasoning to align on the plan/spec, then balanced/fast models for mechanical steps.
3. **2-Strike Switch Rule.** After 2 unsuccessful fix attempts by one model, summarize the root evidence and switch models in a clean session.

---

## 2. Hands-On Benchmark Worksheet (Complete with 3 Real Tasks)

Run each task below on a **Fast model** and a **High-Reasoning model** (or across **Gemini 4** vs **Claude**), then record honest observations.

### Benchmark Task 1: Boilerplate / Routine Implementation
- **Task Description:** *(e.g., Add DTO mapper + unit tests for endpoint X)*
- **Fast Model Used:** ` `
  - Latency / Feel:
  - Bugs or Style Mismatches:
- **Reasoning Model Used:** ` `
  - Latency / Feel:
  - Noticeable Quality Gain? (`Yes / No`):
- **Winner for Future Tasks:** ` `

### Benchmark Task 2: Tricky Bug Investigation
- **Task Description:** *(e.g., Diagnose intermittent timeout / null edge case / async race)*
- **Fast Model Used:** ` `
  - Did it find the true root cause or guess symptoms?
- **Reasoning Model Used:** ` `
  - Did it find the true root cause or catch extra edge cases?
- **Winner for Future Tasks:** ` `

### Benchmark Task 3: Design / Multi-File Refactor
- **Task Description:** *(e.g., Extract shared module / design API contract)*
- **Model A Used:** ` `
  - Cleanliness & adherence to repo patterns (1–5):
- **Model B Used:** ` `
  - Cleanliness & adherence to repo patterns (1–5):
- **Winner / Best Combo (e.g., Plan with A, Review with B):** ` `

---

## 3. Rulebook Updates After Benchmarking

- [ ] Updated my default model routing table above based on real measurements
- [ ] Identified at least 1 task type where a fast model is "good enough" (saves quota)
- [ ] Identified at least 1 task type where deep reasoning clearly prevented a subtle bug
