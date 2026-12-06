# Phase 04: Multi-Agent Orchestration, Automation & AI DevOps

> **Capability Shift:** Individual Contributor → **Force Multiplier / Workflow Orchestrator**  
> **Suggested Duration:** Weeks 13–18  
> **Core Question:** *How do I scale my impact beyond one chat thread by orchestrating parallel agents, reusable workflows, and automated quality pipelines?*

---

## 1. Why This Phase Matters

Working with one agent synchronously makes *you* faster. Designing **repeatable agentic workflows, custom skills, isolated parallel tasks, and automated CI/CD checks** multiplies the output of an entire codebase or team.

Phase 04 teaches you to engineer the *factory*, not just the individual parts.

---

## 2. Core Skills to Build

### A. Multi-Agent & Parallel Task Decomposition
- Decompose large initiatives into **independent, non-overlapping slices** (e.g., research vs. implementation vs. test authoring vs. adversarial code review) that can run concurrently in isolated workspaces/worktrees.
- Apply **Role Separation**: never rely solely on the same session that wrote the code to be your only reviewer—use an independent reviewer agent with a strict rubric.
- Manage integration risk: small PRs, clean git worktrees/branches, deterministic merge checks.

### B. Building Reusable Agent Assets
- Turn recurring team workflows into version-controlled **skills, custom subagents, slash commands, and hooks**:
  - PR review checklists
  - Migration/upgrade playbooks
  - Incident triage & log analysis workflows
  - Scaffolding generators matching team architecture
- Version, test, and prune these instructions like production code—stale rules hurt agent performance.

### C. AI in CI/CD, Testing & Operations
- Integrate AI safely into CI/CD pipelines:
  - Semantic PR review bots (focused on high-signal risks, not noisy nitpicks)
  - Automated failure triage on flaky or broken CI builds
  - Headless background agents for routine chores (dependency updates, doc sync, lint/type migrations)
- Enforce **sandboxing, permissions, and human approval gates** on any action affecting production, infrastructure, or irreversible state.

### D. Measuring Quality with Lightweight Evals
- Stop relying on "vibes" to judge whether a prompt, model, or agent workflow improved.
- Build small **evaluation suites** (10–30 realistic test cases with pass/fail rubrics) to compare models, skills, or workflow changes objectively.

---

## 3. Anti-Patterns to Eliminate

| Habit to Drop | Upgrade To |
| :--- | :--- |
| Running 5 parallel agents on overlapping files and dealing with merge chaos | Partition ownership cleanly by module/branch before fanning out |
| Noisy AI PR bots leaving 30 low-value style comments per PR | Configure deterministic linters for style; reserve AI review for logic, security, and architecture |
| Giving autonomous pipelines broad write/prod permissions | Enforce least-privilege sandboxing, dry-runs, and explicit human approval gates |
| Changing prompts/workflows without verifying regressions | Track a small repeatable set of benchmark tasks before and after changes |

---

## 4. Reference Reading (`topics/`)

- [02. AI Coding Agents & Autonomous SWE](../topics/02-ai-coding-agents.md)
- [06. Code Review, CI/CD & AI in DevOps](../topics/06-code-review-and-devops.md)
- [09. Security, Privacy & Code Safety](../topics/09-security-privacy-governance.md)

---

## 5. Hands-On Drills (`practice/`)

1. **Two-Agent Build & Adversarial Review**: Implement a feature with one agent session, then spin up a *fresh* reviewer agent with zero prior bias and a strict review rubric to critique the diff. Measure what it catches.
2. **Author a Reusable Skill or Workflow**: Pick a task you repeat weekly (e.g., writing migration checklists, reviewing SQL/API changes, triaging failing tests) and turn it into a reusable skill/template.
3. **Parallel Worktree Sprint**: Split a multi-part task into 2–3 clean, independent sub-tasks across isolated branches/worktrees, execute them in parallel, and integrate cleanly with full test verification.
4. **Mini-Eval Harness**: Create 10 real engineering prompts/cases from your work and benchmark 2 different models or prompt setups with an explicit pass/fail rubric.

---

## 6. Exit Criteria (Ready for Phase 05?)

- [ ] I can cleanly decompose a larger engineering task into parallelizable, low-conflict agent workstreams.
- [ ] I have built and refined at least 2 reusable agent skills, workflows, or automation scripts used in real work.
- [ ] I use independent verification/review loops rather than trusting a single agent session end-to-end.
- [ ] I understand and apply sandboxing, least-privilege permissions, and human-in-the-loop approval boundaries for automation.
- [ ] I logged my Phase 04 metrics and lessons in `reflections/`.
