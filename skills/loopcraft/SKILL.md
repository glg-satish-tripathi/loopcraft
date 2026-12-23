---
name: loopcraft
description: "Investigate substantive questions and deliver repository changes with an adaptive workflow. Use for investigations, project planning, implementation, verification, and resume; answer simple questions directly."
license: MIT
---

# Loopcraft

Use for substantive investigations and delivery work, including when explicitly requested. Answer simple questions directly without artifacts or workflow ceremony. Respect an explicit scope such as research only, plan only, or one task; editing this skill does not itself invoke the workflow.

First distinguish investigation from delivery. Investigations seek an answer; delivery changes a system or repository. Choose a path after a brief inspection using clarity, scope, impact, uncertainty, and reversibility. State the path and why; the user may override it. If new evidence changes the appropriate path, explain and adjust. A small change is not necessarily low impact.

- **Quick investigation:** a focused question. Gather evidence and answer with sources and uncertainty. No artifact or approval by default.
- **Standard investigation:** broad investigation across sources or components. Gather evidence and report findings and uncertainty; write `research.md` when useful or requested. Do not require a plan, tasks, or approval to investigate. An investigation remains Quick or Standard regardless of complexity; stop after findings unless implementation is separately requested.
- **Quick delivery:** clear, bounded, low-impact, reversible work. Inspect, implement, verify, and report; no formal artifact or workflow approval by default.
- **Standard delivery:** a feature or enhancement with a reasonably clear outcome and approach. Research as needed, then write a concise proposal in `specs/<id>-slug/work.md` and obtain explicit approval before implementation. Work items are optional.
- **Deep delivery:** a feature or project needing substantial design, discovery, coordination, or decisions because of uncertainty, new architecture, integrations, or impact. Investigate, discuss material decisions when needed, and propose the next useful milestone in `work.md`. Add work items when they help coordination; do not plan the whole project in detail or force a separate research stop. Obtain explicit approval before implementation.

Research-only and plan-only requests stop at the requested boundary. If the request requires clarification that changes the goal or approach, ask; make routine decisions independently.

## References

Read only what applies: [research](references/research.md), [combined planning](references/work.md), [implement](references/implement.md), [verify](references/verify.md), [resume](references/resume.md), and [handoff on request](references/handoff.md). Use [work template](assets/work-template.md) for a delivery proposal.

## Boundaries and state

- Standard and Deep delivery require explicit approval of the proposal and any included work items before implementation. Record approval and date in `work.md` only after the user approves. Approval covers its scope, not separate permissions for remote, destructive, Git, or infrastructure actions. Honor stricter repository instructions.
- On material change to approved goals, scope, or approach, explain it, update the work document, mark it Draft, and obtain approval again. Record routine adjustments without resetting approval. Never claim verification not run.
- Store artifacts in the repository owning the work under `specs/<id>-slug/`. Quick work needs no file unless useful or requested. Keep secrets out of artifacts.
- Use `loopcraft-adr` and `loopcraft-ship` only when explicitly requested or applicable under the user's instructions; honor repository Git rules.

**Next:** select the path and applicable reference.
