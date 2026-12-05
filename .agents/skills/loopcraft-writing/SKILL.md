---
name: loopcraft-writing
description: "Apply a project's writing standard to Loopcraft artifacts and agent-authored technical text. Use when writing or revising research, plans, tasks, verification records, handoffs, ADRs, or PR text. Load the project's specific writing skill, such as acp-ste100, when the repository provides one."
license: MIT
---

# Loopcraft writing

Loopcraft does not impose one writing standard on every repository. Use this companion skill to apply the writing rules selected by the current project.

## Procedure

1. Read the repository's `AGENTS.md`, `CLAUDE.md`, or equivalent writing guidance.
2. Identify the output type: research, plan, task, verification record, handoff, ADR, PR text, or technical explanation.
3. Load the project-provided writing skill when one exists. For example, load `acp-ste100` when the project adopts ASD-STE100-inspired writing rules.
4. Preserve the original meaning, scope, modality, conditions, identifiers, and evidence.
5. Use the project's required structure and keep stable task and acceptance-criterion IDs unchanged.
6. Use plain, active, unambiguous language for procedures, safety text, tool descriptions, and status records.
7. Report unverified claims as unverified. Do not make a result sound stronger than its evidence.

## Boundaries

- Do not impose STE100 on creative, marketing, or user-requested voice when the project does not require it.
- Do not reproduce an external writing standard's protected dictionary unless its license permits it.
- Do not rewrite verbatim user text, code, identifiers, paths, or command syntax.
- Do not remove a condition, hedge, number, or scope qualifier to make text shorter.
- Do not add a writing skill to a project without checking its instructions and license.

## Output

Return the requested artifact in the repository's required format. Do not add a style summary unless the user asks for one.

**Next:** return to the active Loopcraft phase.
