# PR draft (not published)

Title: `docs(troubleshooting): explain session recovery exhaustion`

## Description

Adds a short troubleshooting section for the message "Execution was interrupted repeatedly and will not be resumed automatically."

The section explains the default per-turn recovery limit, distinguishes recovery exhaustion from server instability, and describes how to continue safely without blindly repeating external operations.

## Issue

Documentation-only contribution; no issue is claimed. Confirm the current contribution template and requirements before submission.

## Verification

- Original author checked the recovery implementation on v2.5.0 and v2.5.1.
- Independent editorial review confirmed the default limit, durable attempt accounting and terminal failure in upstream dev.
- Links point to existing troubleshooting sections in the reviewed MDX.
- Documentation build and final template validation are pending.

Only the change to `services/site/src/docs/content/troubleshooting.mdx` belongs in the upstream PR. Review materials, translations and diagrams are excluded. Prepare a clean branch from current upstream dev with the final MDX change, not the full review branch.

- [ ] Documentation build passed
- [ ] Current PR template verified
- [x] No unrelated changes intended for upstream
