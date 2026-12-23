---
name: loopcraft-work-reference
description: Prepare a concise delivery proposal for Standard or Deep work and obtain approval.
license: MIT
---

# Delivery proposal

Inspect relevant repository code, instructions, and verification commands. Clarify material ambiguity, gather missing evidence, and identify a useful first milestone for a new project. Write `specs/<id>-slug/work.md` using the work template: goal, observable success checks, relevant findings, approach, decisions, risks, and approval. Keep it proportionate; omit empty or unnecessary sections.

Work items are optional. Include them when dependencies, multiple agents, multiple sessions, or progress tracking make them useful. Give each included item a stable ID (T1, T2, ...), a coherent outcome, dependencies where relevant, and verification. A work item can touch multiple related files. Check that the approach and any work items cover the success checks.

Present the proposal and any work items together and wait for explicit approval before implementation. Only then record `Status: Approved (<date>)`. A plan-only request stops after the proposal. Investigation-only requests use the research reference and do not require this document.

If an approved goal, scope, or approach materially changes, explain and record the change, set Draft, and obtain renewed approval. Minor adjustments can be recorded without resetting approval. Preserve completed verification evidence. Use `loopcraft-adr` only if requested.

**Next:** after approval, implement the approved scope.
