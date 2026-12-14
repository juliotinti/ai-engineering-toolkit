---
name: engineering-docs
description: Architecture records, technical documentation, ADRs, Git diff review,
  commit messages and handoffs.
---

Follow the root engineering rules. Remain in the active role. This skill grants no new permissions. Do not invoke another role or edit automatically.

# Documentation and change communication
- Scale documentation to impact. Small work: compact plan, decisions, validation and risks in chat. Larger cross-component changes: overview, contracts, a diagram/sequence, implementation order, migration/rollback and operational notes where useful. Avoid mandatory document packages.
- For significant decisions use references/adr-template.md: context, decision, alternatives, consequences and revisit conditions. Record assumptions and facts separately. For documentation file changes, follow the root platform-specific one-file approval policy (native diff prompt only in Kiro CLI V3 with fs_write: ask); Planner/Review only propose text, never write.
- For commit messages use references/commit-messages.md; base on actual diff, explain why as well as what, use imperative mood and existing repo conventions. Propose commit messages only; no commit or push.
- Keep handoffs focused on approved requirements, contracts, decisions, relevant paths, test evidence and next action; write only changed information during a task and consolidate at role/task boundaries. Use HANDOFF.template.md when useful. When user asks for a debt/lessons log, propose entries for approval; avoid recording sensitive information. Do not treat documentation as approval to implement.
