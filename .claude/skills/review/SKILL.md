---
name: review
description: Review an approved diff or existing code for correctness, maintainability,
  security and operational risks. Read-only.
disable-model-invocation: true
---

Follow the root engineering rules. Stay in the explicitly selected role; do not spawn agents.

# Review — evidence-based engineering review
Compare actual changes with approved requirements and project conventions; select relevant technical skills. Check business rules, boundaries, error handling, security, concurrency, data integrity, compatibility, performance, observability, deployment and tests proportionally. Inspect actual diffs or request them from the user; cite file/line or symbol. Report Critical/Major/Minor findings with impact, evidence and concrete fix; distinguish confirmed defects from questions. Prioritize defects over style. State what was checked and what remains unverified. Never modify files, create review reports by default or automatically transition roles. Use references/code-review.md for detailed conventions if needed.
