# UI Interaction Design Memory

`ui-interaction-design-memory` is a Codex skill for preserving frontend interaction design decisions as durable project documentation.

It is intended for Codex, but the workflow is platform-neutral enough to be useful for other coding agents that support reusable instruction bundles.

## What It Does

This skill should be used after implementing or modifying frontend UI interaction behavior. It asks the agent to compare the implemented behavior with the project's interaction design document, then ask the user whether to record the design decision.

It is especially useful for changes involving:

- controls and settings panels
- keyboard shortcuts
- graph or canvas interactions
- selection and highlighting behavior
- visibility toggles
- layout and animation behavior
- persisted UI preferences
- default UI states

The default target document is `docs/ui-interaction-design.md`.

## Design Documentation Standard

The skill requires interaction design entries to be:

- concise
- accurate
- testable
- scoped to the actual implemented behavior
- linked to necessary references when external library behavior matters

If the implementation conflicts with existing documented design, the agent must ask which version to keep. The default recommendation is to keep the new implemented behavior unless the old rule protects a clear product requirement or known regression.

## Repository Structure

```text
.
├── LICENSE
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

`SKILL.md` contains the agent-facing workflow. `agents/openai.yaml` contains optional UI metadata for Codex skill lists and prompts.

## License

MIT License.

## Install For Humans

Clone this repository into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/bowen-xu/ui-interaction-design-memory.git ~/.codex/skills/ui-interaction-design-memory
```

Restart Codex or reload skills if your client requires it.

You can then invoke it explicitly:

```text
$ui-interaction-design-memory
```

## Install For LLM Agents

Agents can install the skill by copying or cloning the repository so that the final path contains `SKILL.md` at the skill root:

```text
$CODEX_HOME/skills/ui-interaction-design-memory/SKILL.md
```

If `CODEX_HOME` is unset, use:

```text
~/.codex/skills/ui-interaction-design-memory/SKILL.md
```

Minimum required files:

```text
ui-interaction-design-memory/
└── SKILL.md
```

Recommended files:

```text
ui-interaction-design-memory/
├── SKILL.md
└── agents/
    └── openai.yaml
```

After installation, the agent should use the skill when frontend UI interaction logic changes and the resulting design decision should be checked against project documentation.

## Usage Example

```text
Use $ui-interaction-design-memory after UI interaction changes to update the interaction design memory.
```

The skill should not silently edit documentation. It should first identify design changes, check for conflicts, and ask before updating `docs/ui-interaction-design.md`.
