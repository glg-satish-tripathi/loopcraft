# IT'S STILL IN DEVELOPMENT.

# Loopcraft

Loopcraft is a spec-driven delivery workflow packaged as portable Agent Skills for Claude Code, Codex, and Pi.

Loopcraft adapts the delivery process to the request: Quick for focused investigations and bounded changes, Standard for broad investigations and clear delivery, and Deep for delivery needing substantial design or coordination. Investigations end with evidence-based findings. The workflow is global-first; install it once and keep useful work artifacts in the owning repository under `specs/`.

## Install

### From a cloned repository

```bash
git clone https://github.com/glg-satish-tripathi/loopcraft.git
cd loopcraft
node bin/loopcraft.js init --agent codex --global
```

This is useful when you want to test the latest repository checkout before publishing a package.

### Install the CLI globally from Git

```bash
npm install --global git+https://github.com/glg-satish-tripathi/loopcraft.git
loopcraft init --agent codex --global
```

To update that Git-based installation after new commits are pushed:

```bash
npm install --global git+https://github.com/glg-satish-tripathi/loopcraft.git
loopcraft init --agent codex --global
```

### Remove it

Uninstalling the CLI does not remove skills that were already copied into an agent's skill directory. Remove both explicitly:

```bash
# Remove the globally installed CLI
npm uninstall --global loopcraft

# Remove the global Pi installation
rm -rf ~/.agents/skills/loopcraft ~/.agents/skills/loopcraft-adr ~/.agents/skills/loopcraft-ship ~/.agents/skills/loopcraft-writing ~/.agents/skills/.loopcraft-manifest.json
```

Use the corresponding directory for another agent:

```bash
# Claude Code
rm -rf ~/.claude/skills/loopcraft ~/.claude/skills/loopcraft-adr ~/.claude/skills/loopcraft-ship ~/.claude/skills/loopcraft-writing ~/.claude/skills/.loopcraft-manifest.json

# Codex
rm -rf ~/.codex/skills/loopcraft ~/.codex/skills/loopcraft-adr ~/.codex/skills/loopcraft-ship ~/.codex/skills/loopcraft-writing ~/.codex/skills/.loopcraft-manifest.json
```

For a project-local installation, run the same removal against `.agents/skills/` or `.claude/skills/` inside that project. These commands remove only the four Loopcraft skill directories and their manifest.

### Install from the project directory

From a checkout of the repository:

```bash
# Install globally for one agent
node bin/loopcraft.js init --agent codex --global
node bin/loopcraft.js init --agent claude --global
node bin/loopcraft.js init --agent pi --global
```

Global destinations are:

| Agent | User skill directory |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| Pi | `~/.agents/skills/` |

To pin the workflow to one repository instead:

```bash
node bin/loopcraft.js init --agent codex --dir .
```

Project installation writes to `.claude/skills/` for Claude Code and `.agents/skills/` for Codex or Pi. Existing files are preserved as conflicts; use `--force` only when you intend to overwrite them. Use `--dry-run` to inspect changes first.

Rerunning `init` upgrades files that Loopcraft installed on an earlier run. A small `.loopcraft-manifest.json` records those file hashes so a newer version can update them safely. If a user edited an installed file, it is reported as a conflict and left untouched. Older installations from before the manifest was introduced require one intentional migration run with `--force`.

```bash
node bin/loopcraft.js init --agent pi --global --force
```

## Use it

The main skill is `loopcraft`. It replaces separate start, research, plan, tasks, implement, verify, resume, and handoff skills.

```text
Claude Code: /loopcraft
Pi:          /skill:loopcraft
Codex:       ask Codex to use the loopcraft skill
```

Examples:

```text
Start work on issue #123. Begin with research only.
Plan this feature using the existing Loopcraft workflow.
Grill me on this plan until we agree.
Continue the work in specs/123-health-check/.
Implement the next approved task and verify it.
Review the local diff with a fresh reviewer agent.
Create a handoff for this work.
Write a handoff a human can read.
```

Loopcraft first distinguishes investigations from delivery. Focused investigations use Quick; broader ones use Standard. Both produce findings without plan or task approval, and a research artifact is optional. Simple questions need no workflow artifacts.

For delivery, Quick covers clear, bounded changes; Standard covers reasonably clear features; Deep covers work needing substantial design or coordination. Standard and Deep delivery use one `specs/<id>-slug/work.md` proposal and one approval before implementation. Task IDs are optional, useful for dependencies, multiple agents, or long-running work. A research-only or plan-only request stops at that boundary. Separate authorization and repository guardrails still apply.

## Project artifacts

Delivery proposals record the outcome, success checks, findings, approach, approval, and verification in `work.md`. Add work items or research when useful. Write a handoff file only on request. Quick work does not require an artifact.

## Optional writing standards

Loopcraft does not impose one writing standard on every repository. Use `/skill:loopcraft-writing` when a Loopcraft artifact or technical message must follow project-specific writing rules. The companion skill loads the repository's writing standard, such as `acp-ste100`, when the project provides one. It preserves meaning, modality, evidence, identifiers, and required artifact structure. It does not impose STE100 on creative or marketing text.

## Design decisions

### Stable task and criterion IDs

When work items help coordination, give them stable IDs so dependencies and verification can refer to them across sessions. Each item is a coherent outcome and can touch multiple related files.

## Skill layout

```text
skills/
├── loopcraft/
│   ├── SKILL.md
│   ├── references/       # phase instructions, loaded on demand
│   └── assets/           # work, research, and handoff templates
├── loopcraft-adr/
│   ├── SKILL.md
│   └── adr-template.md
├── loopcraft-ship/
│   └── SKILL.md
└── loopcraft-writing/
    └── SKILL.md
```

Only skill metadata is visible during discovery. When `loopcraft` is selected, the agent reads its main `SKILL.md`, then the reference and template needed for the current phase. ADR and shipping instructions remain separate because they are optional and can have outward-facing effects.

## CLI

```text
loopcraft init --agent <claude|codex|pi> [--global] [--dir <path>] [--dry-run] [--force]
loopcraft --version
```

The CLI is idempotent: a second install reports unchanged files, previously managed files are reported as updates when the bundled version changes, and edited destination files are reported as conflicts instead of being silently replaced.

## Development

Run the test suite:

```bash
npm test
```

The tests cover installation for all three agents, global and project destinations, conflict handling, dry runs, CLI behavior, skill metadata, references, and complete skill installation, including the optional writing companion.

## License

MIT
