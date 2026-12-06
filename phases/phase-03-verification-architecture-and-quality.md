# Phase 03: Verification, Quality & Agent-Friendly Architecture

> **Capability Shift:** Code Producer → **Systems Verifier & Architect**  
> **Suggested Duration:** Weeks 8–12  
> **Core Question:** *When AI can generate thousands of lines of code in minutes, how do I guarantee correctness, security, and long-term maintainability instead of accumulating cognitive debt?*

---

## 1. Why This Phase Matters

The biggest risk in the AI era is not writing code too slowly—it is **shipping plausible-looking code that hides subtle bugs, security holes, duplicated abstractions, and architectural rot ("cognitive debt")**.

Phase 03 upgrades your core engineering moat: **verification rigor**, **security awareness**, and **agent-friendly software architecture** that forces correctness mechanically.

---

## 2. Core Skills to Build

### A. Mechanical Verification & AI-TDD
- Practice **Test-First / Contract-First AI Development**: define types, schemas, invariants, and tests *first* so the compiler and test runner become an objective oracle for AI output.
- Go beyond happy-path unit tests: use **property-based testing**, **boundary/edge-case suites**, **integration tests**, and **mutation testing** to catch weak AI-generated tests (e.g., tests that mock away the real bug).
- Build fast local feedback loops (strict typechecking, linting, formatting, static analysis) that automatically reject sloppy generated code.

### B. Deep Code Review & Debugging Mastery
- Shift from syntax review to **semantic and risk-focused review**:
  - Data integrity, transaction boundaries, and idempotency
  - Concurrency, race conditions, timeouts, and memory/resource leaks
  - Backward compatibility, schema migrations, and API contract drift
  - Dead code, over-engineering, and duplicated logic introduced by AI
- Sharpen **first-principles debugging**: when an agent gets stuck in a loop guessing fixes, step in, form a hypothesis, inspect state/telemetry, and isolate root cause systematically.

### C. Agent-Friendly Architecture
- Design codebases that are easy for *both* humans and agents to reason about:
  - Small, cohesive modules with explicit boundaries and narrow interfaces
  - Strict typing and runtime schema validation (e.g., TypeScript strict mode, Zod, Pydantic, Protobuf/OpenAPI)
  - Clear dependency direction (avoid tangled global state and implicit side effects)
  - Co-located tests and predictable directory structure
- Actively pay down **cognitive debt**: reject clever or redundant abstractions even if they "pass tests."

### D. AI-Era Security & Code Safety
- Guard against AI-specific failure modes: **slopsquatting** (hallucinated package names), insecure defaults, missing auth/authorization checks, SQL/command injection, and **indirect prompt injection** in agent workflows.
- Enforce **secret hygiene** and **data privacy** (never leak credentials, customer PII, or proprietary secrets into unsafe prompts/logs).

---

## 3. Anti-Patterns to Eliminate

| Habit to Drop | Upgrade To |
| :--- | :--- |
| "It compiles and tests pass" rubber-stamping | Inspect whether the tests actually assert real invariants instead of tautologies |
| Letting AI invent new helpers instead of reusing existing modules | Point agents to canonical abstractions and enforce DRY boundaries in review |
| Asking AI to "fix the failing test" blindly | Verify whether the *implementation* is wrong or the *test* was weakened |
| Installing every dependency an LLM recommends | Audit package existence, maintenance, license, and necessity before adding |

---

## 4. Reference Reading (`topics/`)

- [04. Software Architecture & Agent-Friendly Design](../topics/04-software-architecture.md)
- [05. AI-Driven Testing & Code Verification](../topics/05-testing-and-verification.md)
- [09. Security, Privacy & Code Safety](../topics/09-security-privacy-governance.md)

---

## 5. Hands-On Drills (`practice/`)

1. **Bug-Hunt Review Drill**: Take a medium AI-generated PR (yours or a lab project) and perform a structured audit specifically for (a) subtle edge-case bugs, (b) missing failure handling, (c) weak tests, and (d) architectural drift. Document every issue found.
2. **Contract-First Refactor**: Refactor a loosely typed or messy module into strict types + schema validation + co-located unit/integration tests, then benchmark how reliably an agent modifies it before vs. after.
3. **Security Checklist Audit**: Create a reusable 10-point security review checklist tailored to your stack (auth, validation, deps, secrets, injection) and run it on 3 real PRs.

---

## 6. Exit Criteria (Ready for Phase 04?)

- [ ] My default workflow uses strict types, linters, and meaningful automated tests as guardrails for AI code.
- [ ] I can spot weak/mock-heavy AI tests and replace them with high-signal behavioral tests.
- [ ] I have a repeatable code-review checklist that catches architecture, reliability, and security flaws—not just formatting.
- [ ] I have refactored at least one module specifically to make its boundaries cleaner and more agent-friendly.
- [ ] I logged my Phase 03 post-mortem and skill audit in `reflections/`.
