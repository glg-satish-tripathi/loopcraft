---
name: loopcraft
description: "Investigate substantive questions and deliver repository changes with an adaptive workflow. Use for investigations, project planning, implementation, verification, resume, and handoff; answer simple questions directly."
license: MIT
---

# Loopcraft

Use for substantive investigations and delivery work, including when explicitly requested. Answer simple questions directly without artifacts or workflow ceremony. Respect an explicit scope such as research only, plan only, or one task; editing this skill does not itself invoke the workflow.

Inspect the request and relevant context, then choose a path using clarity, scope, impact, uncertainty, and reversibility. Say which path and why. The user can choose or change the path. Escalate when new evidence changes the risk, scope, or decisions; explain why. A small change is not necessarily low impact.

- **Quick:** clear, bounded, low-impact, reversible work. Inspect, implement, verify, and report; no formal artifact or approval by default. For a substantial investigation, gather evidence and report findings without implementing. Create an artifact when useful or requested.
- **Standard:** a clear outcome with multiple steps or a meaningful approach choice. Research as needed, then write one combined plan and tasks in `specs/<id>-slug/work.md`. Present it and wait for explicit approval before implementation. After approval, implement the approved tasks through completion, verifying each, unless the user limited the scope.
- **Deep:** material uncertainty, consequential impact, architectural decisions, or broad scope. Investigate, resolve important decisions with the user when needed, and propose a milestone. Use the same combined work document and approval as Standard; separate research or decision documents and earlier discussion are optional when useful. Do not force a research stop. Plan the next useful milestone, not the whole project in detail.

An investigation question calls for evidence and a clear answer, not a plan or implementation unless requested. For research only or plan only, stop at the requested boundary. If the request requires clarification that changes the goal or approach, ask; make routine decisions independently.

## References

Read only what applies: [research](references/research.md), [plan](references/plan.md), [tasks](references/tasks.md), [implement](references/implement.md), [verify](references/verify.md), [resume](references/resume.md), and [handoff](references/handoff.md). Use [work template](assets/work-template.md) for a new combined plan.

## Boundaries and state

- Standard and Deep require explicit approval of the combined plan and tasks before implementation. Record approval and date in `work.md` only after the user approves. Approval covers its scope, not separate permissions for remote, destructive, Git, or infrastructure actions. Honor stricter repository instructions.
- On material change to approved goals, scope, or approach, explain it, update the work document, mark it Draft, and obtain approval again. Record routine adjustments without resetting approval. Never claim verification not run.
- Existing `plan.md` and `tasks.md` remain valid. Preserve their existing approval states; do not infer one approval from another or migrate them silently. Follow the legacy rules in the references when resuming them.
- Store artifacts in the repository owning the work under `specs/<id>-slug/`. Quick work needs no file unless useful or requested. Keep secrets out of artifacts.
- Use `loopcraft-adr` and `loopcraft-ship` only when explicitly requested or applicable under the user's instructions; honor repository Git rules.

**Next:** select the path and applicable reference.
