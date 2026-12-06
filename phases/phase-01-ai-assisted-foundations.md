# Phase 01: AI-Assisted Foundations & Model Fluency

> **Capability Shift:** Manual Coder → **AI-Augmented Engineer**  
> **Suggested Duration:** Weeks 1–3  
> **Core Question:** *How do I use AI models and daily coding tools deliberately—fast when speed matters, deep when correctness matters—without turning off my own engineering brain?*

---

## 1. Why This Phase Matters

Most engineers start using AI by treating it like a smarter Google search or blindly accepting autocomplete. That gives a small speed boost, but also creates subtle bugs, wasted quota, and shallow understanding.

Phase 01 builds **model fluency** and **prompt discipline**: knowing which model tier to reach for, how to frame engineering tasks cleanly, and how to keep yourself in the driver's seat.

---

## 2. Core Skills to Build

### A. Model Fluency & Routing
- Understand the difference between **fast/lightweight models** (boilerplate, inline edits, search, summarization) and **deep reasoning/planning models** (architecture, tricky debugging, multi-file refactors).
- Know how to work across model families (e.g., Gemini, Claude, GPT) by matching model strengths to task types instead of using one default for everything.
- Understand core LLM mechanics that directly affect coding: **context window limits**, **token budgets**, **thinking/reasoning effort**, and **hallucination patterns**.

### B. Precision Prompting for Engineers
- Write prompts using **Context + Constraints + Input/Output Contract + Verification Criteria** instead of vague one-liners.
- Use **Few-Shot Examples** from your own codebase so generated code follows your conventions, error handling, and typing style.
- Apply **Draft-and-Critique**: ask the model to attack its own output for edge cases, race conditions, and unnecessary complexity before you accept it.

### C. Tight Human-in-the-Loop Editing
- Master inline diff workflows and next-edit suggestions inside your daily IDE.
- Work in **small batch sizes** (one cohesive function, test suite, or refactor at a time) so every diff stays easy to verify mentally.
- Practice **zero-blind-accept**: never commit code you cannot explain line-by-line.

---

## 3. Anti-Patterns to Eliminate

| Habit to Drop | Upgrade To |
| :--- | :--- |
| Using the heaviest reasoning model for trivial renames or boilerplate | Route simple edits to fast models; save reasoning models for design & hard bugs |
| Asking *"fix this bug"* without logs, expected behavior, or constraints | Provide reproduction steps, stack trace, relevant code, and invariants |
| Accepting 300-line AI diffs without reading every branch | Demand small, incremental diffs and trace edge cases yourself |
| Letting a single bloated chat session drag across unrelated tasks | Start fresh threads per task to avoid context rot |

---

## 4. Reference Reading (`topics/` & `questions/`)

- [01. AI-Assisted Coding & Pair Programming](../topics/01-ai-assisted-coding.md)
- [07. LLM Foundations & Model Mechanics](../topics/07-llm-foundations-for-swe.md)
- [Q&A 01: How to Use Gemini 4, Claude, and GPT Models Effectively with Google AI Pro](../questions/01_how_to_use_gemini_4_claude_and_gpt_in_google_ai_pro.md)

---

## 5. Hands-On Drills (`practice/phase-01/`)

1. **[Model Routing Rulebook & Benchmark](../practice/phase-01/01-model-routing-rulebook.md)**: Take 3 real tasks (1 boilerplate task, 1 tricky bug investigation, 1 architecture/refactor). Run them across a fast model vs. a high-reasoning model and log quality, latency, and mistakes.
2. **[Precision Prompting Playbook & Refactoring Drill](../practice/phase-01/02-precision-prompt-playbook.md)**: Save 5 weak prompts you caught yourself writing this week and rewrite each with explicit context, contract, constraints, and verification criteria.
3. **[Explain-Before-Commit & Hallucination Catch Log](../practice/phase-01/03-explain-before-commit-log.md)**: For 5 consecutive workdays, write a 2-sentence explanation of *why* each AI-generated change works and what edge case it handles before committing, and log at least 3 subtle AI mistakes caught in review.

---

## 6. Exit Criteria (Ready for Phase 02?)

- [ ] I have a clear personal rulebook for choosing between fast models and deep reasoning models.
- [ ] My prompts consistently specify constraints, existing code conventions, and expected behavior.
- [ ] I break AI tasks into small, reviewable diffs instead of giant one-shot rewrites.
- [ ] I caught and fixed at least 3 subtle AI hallucinations or edge-case flaws during review.
- [ ] I logged my Phase 01 takeaways in [Phase 01 Review](../reflections/phase-01-review.md).
