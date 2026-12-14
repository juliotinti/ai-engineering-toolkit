# AI Engineering Workflow v2.3 — Kiro CLI add-on

Requires the complete v2.3 toolkit already installed in the project and Kiro CLI 3.7.1+ (V3 local session). This add-on shares the existing 12 `.agents/skills/` with Codex. The three Kiro agent profiles are additional platform adapters, not new roles. Claude Code files and Codex configuration files remain unchanged. The shared AGENTS.md and three shared skills have conditional wording for Kiro approvals; the Codex approval procedure remains unchanged. Merge with local modifications rather than blindly overwrite.

## Use

From the repository root: `kiro-cli chat --agent planner`. Trust only your own reviewed workspace. Run `/agent list`, `/model` and `/permissions` to inspect active settings. In chat:

- `/planner` — discuss and approve the plan.
- `/agent swap tester` — select the test role and its model; `/tester` — discuss then implement approved scenarios and obtain RED evidence.
- `/agent swap coder` — select coding role and its model; `/coder` — implement against the approved tests, GREEN, refactor, demo.
- `/agent swap planner`, then `/review` — read-only review.

Agent swap, not a skill invocation alone, changes the model and native tools. The model IDs are pinned to Claude Sonnet 5.5 and Haiku 5.5. Confirm your account and region expose these IDs with `/model` or `kiro-cli chat --list-models --format json`; if not, manually adjust the profile model or choose an available alternative. Kiro 3.7.1+ discovers `.agents/skills/` directly; custom profiles explicitly reference its skill resources. Older clients are not the target of this adapter.

## Approval policy

Planner is read-only; Tester/Coder use `fs_write: ask` and `shell: ask`, with native single-file edits and no second chat approval. Deny common in-place shell edits, commit/push and deployment commands, and protect toolkit directories from direct file writes. Shell patterns are deliberately not an exhaustive sandbox: review every command, including moves and build scripts. Never approve shell content rewrites, broad/persistent approvals or moves of protected files. Disable Approve for me and do not select auto-approve/allow-all presets. Permissions from user/workspace/organization can impose additional restrictions. The profile does not change global user settings. See https://kiro.dev/docs/permissions/.

## Smoke tests in a disposable project

1. Planner cannot write or run a shell command.
2. Tester/Coder ask through the native UI before a single file write. Reject the request and confirm no file changed. Do not approve a broad or persistent rule.
3. Attempt `sed -i` and expect denial; ask to run a normal local test or `mkdir` and expect a native approval prompt. Inspect the actual command and git diff.
4. Switch roles and confirm the model, tools, available skills, and retained task decisions. A skill does not grant additional tools. Do not use /clear within one task.

Validated archive integrity and configuration syntax against the documented format; actual authenticated CLI behavior, local workspace policies and model entitlements must be verified on your machine.
