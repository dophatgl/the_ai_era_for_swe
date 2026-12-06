# Phase 01 — Drill 2: Precision Prompting Playbook for SWEs

> **Goal:** Eliminate vague one-line prompts and standardize high-signal engineering prompts that specify context, constraints, contracts, and verification criteria.  
> **Related:** [Phase 01](../../phases/phase-01-ai-assisted-foundations.md) | [Topic 01: AI-Assisted Coding](../../topics/01-ai-assisted-coding.md)

---

## 1. The 4-Part Engineering Prompt Formula

Every non-trivial coding prompt should answer four things:

```text
1. CONTEXT:      What system/file/pattern are we working in?
2. CONTRACT:     Exact inputs, outputs, types, or expected behavior.
3. CONSTRAINTS:  What NOT to change, libraries/style rules, performance/security limits.
4. VERIFICATION: Edge cases to cover + how we will prove it works.
```

---

## 2. Reusable Daily Templates

### Template A: Feature / Function Implementation
```markdown
Context: In `<file_path>`, we follow `<pattern/style>` (see `<example_file>`).
Task: Implement `<function_or_endpoint>` that takes `<inputs>` and returns `<outputs>`.
Constraints:
- Do not add new third-party dependencies.
- Preserve existing public interfaces and strict typing (no `any` / unchecked casts).
- Handle these edge cases explicitly: `<edge_case_1>`, `<edge_case_2>`.
Verification:
- Write unit tests covering happy path + failure cases.
- Explain any trade-offs or assumptions before/after the diff.
```

### Template B: Bug Investigation (No Blind Guessing)
```markdown
Symptom: `<exact behavior observed>`
Expected: `<exact expected behavior>`
Reproduction / Evidence:
- Steps or failing test: `<steps>`
- Exact error / stack trace: `<trace>`
Relevant files: `<file_1>`, `<file_2>`
Task:
1. List the top 2–3 hypotheses for the root cause before editing any code.
2. Point to the exact lines supporting each hypothesis.
3. Propose the minimal fix and a regression test that fails before the fix and passes after.
```

### Template C: Safe Refactoring
```markdown
Goal: Refactor `<target_module>` to improve `<readability/testability/decoupling>`.
Constraints:
- Zero behavior changes (external API and error shapes must remain identical).
- Keep the diff small and scoped strictly to `<files>`.
- Do not rename unrelated symbols or reformat untouched code.
Verification: Run `<test_command>` and summarize every structural change made.
```

### Template D: Draft-and-Critique (Self-Review Prompt)
```markdown
Review the diff you just generated as a strict Staff Engineer.
Check specifically for:
1. Edge cases (null/empty, boundary values, timezone/encoding, retries/idempotency).
2. Silent error swallowing or misleading error messages.
3. Concurrency, memory, or resource leak risks.
4. Unnecessary abstractions or duplicated helpers already present in this repo.
List concrete issues with line references; if none exist, state what assumptions the code relies on.
```

---

## 3. Reference Examples: Weak vs. Precision Prompts

| # | Weak Prompt (Avoid) | Precision Engineering Prompt (Use) |
| :-: | :--- | :--- |
| **1** | *"Fix the login bug."* | *"In `auth/session.ts`, expired refresh tokens return 500 instead of 401 (stack trace attached). Identify the root cause before editing, fix error handling without changing the token schema, and add a regression test."* |
| **2** | *"Add caching to getUser."* | *"Add a 60s in-memory TTL cache to `getUser(id)` in `users/repo.ts`. Avoid unbounded memory growth (cap at 1,000 entries), ensure cache invalidation on `updateUser`, and add tests for hit/miss/eviction."* |
| **3** | *"Write tests for order service."* | *"Add unit tests for `OrderService.checkout` in `orders/service.test.ts` matching our existing factory helpers. Cover: empty cart, insufficient inventory, duplicate idempotency key, and payment timeout rollback."* |
| **4** | *"Refactor this file, it's messy."* | *"Extract pure validation logic from `handlers/invoice.ts` into `validators/invoice.ts`. Keep HTTP status codes and response JSON unchanged; keep diff under 150 lines and verify with `npm test`."* |
| **5** | *"Optimize this SQL query."* | *"This Postgres query takes 4.2s on 10M rows (`EXPLAIN ANALYZE` attached). Propose index and query rewrites that preserve exact NULL/ordering semantics, and explain trade-offs on write latency."* |

---

## 4. My Weekly Prompt Refactoring Log (Hands-On Drill)

Catch **5 weak prompts** you actually typed this week, rewrite them using the 4-part formula, and note how the output improved:

| # | Date | My Original Weak Prompt | Rewritten Precision Prompt | Output Difference |
| :-: | :--- | :--- | :--- | :--- |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
