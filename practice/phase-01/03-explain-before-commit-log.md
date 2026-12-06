# Phase 01 — Drill 3: Explain-Before-Commit & Hallucination Catch Log

> **Goal:** Build the habit of **zero blind accepts**—understanding every diff you commit and sharpening your eye for subtle AI mistakes.  
> **Related:** [Phase 01](../../phases/phase-01-ai-assisted-foundations.md)

---

## 1. The 30-Second Explain-Before-Commit Checklist

Before committing any AI-assisted diff, verify:
- [ ] **Why it works:** I can explain the logic in 2 plain sentences without looking at the chat.
- [ ] **Edge cases:** I checked null/empty inputs, error paths, retries, and boundary values.
- [ ] **No invented APIs:** Every library method, flag, or config key is real and matches our installed version.
- [ ] **No silent damage:** The AI did not weaken tests, suppress linter warnings, swallow errors, or silently alter unrelated code.
- [ ] **Minimal diff:** There is no dead code, redundant helper, or speculative abstraction.

---

## 2. 5-Day Explain-Before-Commit Streak

Log one real AI-assisted change per day for 5 workdays:

| Day | Date | Task / PR | 2-Sentence Explanation of Why It Works & Edge Case Handled | Verified Manually? |
| :-: | :--- | :--- | :--- | :---: |
| **1** | | | | `[ ]` |
| **2** | | | | `[ ]` |
| **3** | | | | `[ ]` |
| **4** | | | | `[ ]` |
| **5** | | | | `[ ]` |

---

## 3. AI Hallucination & Subtle Bug Catch Log

Target for Phase 01: **Catch and document at least 3 real AI mistakes during review.**

Common patterns to watch for:
- **Hallucinated API / Flag:** Invents a method or option from another version or language.
- **Happy-Path Tunnel Vision:** Handles success cleanly, crashes or leaks state on partial failure.
- **Silent Swallowing:** Catches an exception and returns `null`/`false`/empty array, hiding real failures.
- **Tautological Test:** Mocks the exact function under test or asserts only that a mock was called.
- **Context Blindness:** Re-implements a utility that already exists in your codebase with slightly different semantics.

### Caught Mistakes

#### Catch #1
- **Date / Model:**
- **Task:**
- **What the AI Generated:**
- **Why It Was Wrong / Risky:**
- **How I Caught & Fixed It:**

#### Catch #2
- **Date / Model:**
- **Task:**
- **What the AI Generated:**
- **Why It Was Wrong / Risky:**
- **How I Caught & Fixed It:**

#### Catch #3
- **Date / Model:**
- **Task:**
- **What the AI Generated:**
- **Why It Was Wrong / Risky:**
- **How I Caught & Fixed It:**
