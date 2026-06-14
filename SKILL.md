---
name: ui-interaction-design-memory
description: Use when implementing or modifying frontend UI interaction logic and needing to preserve interaction design decisions in project documentation. Trigger after changes to UI behavior, controls, panels, graph interactions, keyboard shortcuts, visibility toggles, layout behavior, highlighting, animations, selection behavior, persistence, default states, or other frontend interaction rules that should be checked against docs such as ui-interaction-design.md.
---

# UI Interaction Design Memory

Use this skill after implementing or modifying frontend interaction behavior.

## Workflow

1. Identify the interaction design changes made in the current task.

   Focus on user-observable behavior: controls, keyboard shortcuts, selection and highlight behavior, graph layout behavior, visibility toggles, animation behavior, panel behavior, persistence, and default states.

2. Locate the project interaction design document.

   Prefer `docs/ui-interaction-design.md` when it exists. If the project uses another obvious interaction design document, use that file instead.

3. Compare the implemented behavior with the existing documented design.

   Check whether the new behavior adds a new interaction rule, refines an existing rule, contradicts an existing rule, or depends on a library-specific workaround or implementation constraint.

4. Ask before updating the design document.

   Do not silently update interaction design documentation. Ask the user whether to solidify the new behavior into the design document.

   If there is no conflict, ask briefly: `是否将这次 UI 交互设计更新固化到 docs/ui-interaction-design.md？`

   If there is a conflict, describe the old and new rules concretely, then ask which one to keep. Default to the new behavior: `当前实现与已有设计冲突：旧规则是 ...；新规则是 ...。是否按新版更新文档？默认保留新版。`

5. Update the document only after confirmation.

   Keep the update narrow. Modify only the relevant section instead of rewriting unrelated content.

## Documentation Requirements

Write `ui-interaction-design.md` entries with these standards:

- Be concise: describe the rule directly, without implementation diary or long narrative.
- Be accurate: match the actual implemented behavior, defaults, exceptions, and trigger conditions.
- Be testable: phrase rules so future code changes can be checked against them.
- Include necessary reference information: affected component or module, relevant user action or state, important library behavior or workaround, and default values when they matter.
- Include reference links when external behavior informs the design, such as library docs, examples, issues, API references, or code comments.
- Avoid vague phrases like “optimize interaction” unless the concrete interaction rule is also stated.

## Conflict Policy

When implementation and documentation disagree, treat the disagreement as a design decision, not just a documentation edit.

Default recommendation: keep the new implemented behavior, unless the old documented rule protects an explicit product requirement or prevents a known regression.
