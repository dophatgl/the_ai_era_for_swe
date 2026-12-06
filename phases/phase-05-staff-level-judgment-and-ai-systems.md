# Phase 05: High-Leverage Judgment, Product Thinking & AI Systems

> **Capability Shift:** Senior Builder → **Next-Level (Staff+) AI-Era SWE**  
> **Suggested Duration:** Ongoing (Weeks 19+)  
> **Core Question:** *As code generation becomes abundant, how do I master the uniquely human skills—architecture, product judgment, AI system design, and technical leadership—that define top-tier engineers?*

---

## 1. Why This Phase Matters

When any engineer can generate code quickly, **speed of typing stops being a differentiator**. What separates a next-level (Staff / Principal) engineer in the AI era is:
1. Knowing **what is worth building** (and what should be deleted or never built).
2. Making **high-stakes system trade-offs** under real-world ambiguity.
3. Designing **reliable AI-powered systems** in production (evals, latency, cost, fallbacks, observability).
4. Elevating the **entire team's standards, tooling, and judgment**.

---

## 2. Core Skills to Build

### A. System Architecture & Non-Depreciating Fundamentals
- Deepen mastery of distributed systems, data modeling, consistency, caching, queuing, observability, failure domains, and cost/performance trade-offs.
- Design systems for **evolvability and simplicity**: resist building complex features just because AI made them easy to scaffold.
- Own **high-ambiguity production incidents** where root causes span infrastructure, third-party APIs, data anomalies, and human processes.

### B. Product & Business Judgment
- Start from **user pain and business value**, not implementation excitement.
- Write crisp RFCs / Design Docs that clearly lay out:
  - Problem & measurable success criteria
  - Alternatives considered & explicit trade-offs
  - Rollout, rollback, and operational risks
- Develop strong **engineering taste**: knowing when a design is clean, resilient, and minimal versus bloated.

### C. Engineering Production AI Systems (Building *with* AI, not just *using* AI)
- Understand how to ship reliable LLM/agent features inside software products:
  - Structured outputs, deterministic guardrails, and graceful degradation
  - Retrieval/context pipelines, caching, latency & token cost budgets
  - Online/offline evaluation harnesses and drift monitoring
  - Security, privacy, compliance, and human-escalation boundaries
- Know **when NOT to use AI** (when deterministic code, SQL, or a simple rule engine is faster, cheaper, and 100% reliable).

### D. Mentorship & Technical Leadership
- Mentor other engineers (especially juniors) so they build real fundamentals instead of becoming dependent on black-box code generation.
- Define team-wide engineering norms for AI usage: review quality bars, security policies, shared context/skills, and architecture standards.
- Communicate clearly across engineers, PMs, designers, and stakeholders to align priorities and de-risk launches.

---

## 3. Anti-Patterns to Eliminate

| Habit to Drop | Upgrade To |
| :--- | :--- |
| Building features just because AI makes them quick to generate | Challenge scope first—ask *"Should this exist, and what is its maintenance cost?"* |
| Treating AI features as magic black boxes without metrics | Ship evals, fallback paths, cost tracking, and observability from day one |
| Optimizing only your personal coding velocity | Raise the bar for architecture, review standards, and team leverage |
| Letting core fundamentals atrophy by outsourcing all hard thinking | Deliberately solve hard design/debugging problems from first principles regularly |

---

## 4. Reference Reading (`topics/`)

- [08. The Evolving SWE Role & Workflows](../topics/08-ai-native-workflows.md)
- [10. Future Frontiers, Software 3.0 & Learning Roadmap](../topics/10-future-trends-and-roadmap.md)

---

## 5. Hands-On Drills (`practice/`)

1. **Architecture RFC with Trade-Offs**: Write a real 2-page RFC for a complex system or feature. Include 3 concrete options, failure modes, cost/latency estimates, and an explicit "Why not X?" section. Use AI as a *red-team critic*, not the author.
2. **Production AI Feature Prototype**: Design and build a small end-to-end AI-powered workflow (or internal tool) with structured schemas, deterministic fallbacks, cost/latency logging, and a 20-case eval suite.
3. **Cognitive Debt Teardown**: Audit an existing service or repo, identify complexity/bloat, and lead a simplification plan (deleting unnecessary code, tightening contracts, improving observability).
4. **Team Playbook / Mentorship Session**: Document and share a concise engineering guide (e.g., *"How We Review AI-Generated PRs"* or *"Spec-First Workflow Playbook"*) and refine it with peer feedback.

---

## 6. Ongoing Mastery Checkpoints

- [ ] I routinely challenge *whether* and *why* to build something before jumping into implementation.
- [ ] I have authored and defended at least one high-stakes architecture RFC where trade-offs and failure modes were clearly resolved.
- [ ] I can design, evaluate, and operate an AI-powered software feature with measurable reliability, latency, and cost controls.
- [ ] I actively mentor teammates and raise engineering quality standards across my team/organization.
- [ ] I run quarterly skill audits in `reflections/` to identify my highest-leverage growth edge next.
