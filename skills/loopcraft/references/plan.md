---
name: loopcraft-plan-reference
description: Prepare a combined plan and task list for Standard or Deep work and obtain approval.
license: MIT
---

# Plan

Inspect relevant repository code, instructions, and verification commands. Clarify material ambiguity, gather missing evidence, and identify a useful first milestone for a new project. Write `specs/<id>-slug/work.md` using the work template: goal, observable acceptance criteria, sourced findings, approach, risks, decisions, tasks, dependencies, and verification. Present the combined plan and tasks and wait for explicit approval. Only then record `Status: Approved (<date>)`. A plan-only request stops after the proposal.

If an approved goal, scope, or approach materially changes, explain and record the change, set Draft, and obtain renewed approval. Minor adjustments can be recorded without resetting approval. Preserve completed verification evidence.

For legacy `plan.md` and `tasks.md`, retain separate existing approval states and follow the legacy tasks reference; do not silently migrate or infer approval. Use `loopcraft-adr` only if requested.

**Next:** after approval, implement the approved scope.
