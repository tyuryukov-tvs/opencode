# Sources and verified claims

Checked against the official tag `v2.5.1` and `v2.5.0`. Paths are upstream-relative.

## Source references

| Claim | Source |
|---|---|
| Exact message and error type | `packages/core/src/session/execution/restart.ts:48-51` (`RESUME_EXHAUSTED`, type `aborted`) |
| Resume notice text | `packages/core/src/session/execution/restart.ts:45-46` |
| Default budget 10, per turn | `packages/core/src/session/execution/restart.ts:53-63` |
| Exhaustion on the 11th attempt | `packages/core/src/session/execution/restart.ts:143-165` (`attempts > maxAttempts`) |
| Durable counter, reset at terminal release | `packages/core/src/session/store.ts:292-318`; comment in `restart.ts:148-151` |
| At-least-once recovery, possible repeated side effects | `packages/core/src/session/execution/restart.ts:99-100` |
| `service status` is health-based, not PID-based | `packages/cli/src/commands/handlers/service/status.ts:11-12`; `packages/client/src/effect/service.ts` (`discover`) |

## Verified claims

Confirmed from source on both tags:

1. The message is exactly "Execution was interrupted repeatedly and will not be resumed automatically."
2. The default limit is 10 attempts for one turn.
3. The attempt counter is durable and is reset when the terminal event releases the claim.
4. After exhaustion the turn is terminal: it is not resumed automatically.
5. A restart adds a synthetic notice to the conversation and resumes the turn.
6. Recovery is at-least-once; an external action may have run more than once.
7. `opencode service status` can print `stopped` while a process exists, because it reports discovery/health, not process liveness.

Observed in one incident (not a general proof):

8. Eleven restart notices matched eleven server starts; the server restarted roughly every two minutes.
9. After the terminal message the session was idle with `idle_outcome=failed`, and the persisted attempt counter was 0 because it had been reset at release.
10. The session UI showed the error text without the attempt count or recovery state.

## Not claimed

- Why the server restarted; the root cause is still unknown.
- That a restart happens exactly every 120 seconds in every environment.
- That the limit is configurable by users; it is an internal option, not a documented user setting.
- That a manual "resume once" action exists.
- That the UI shows recovery state; item 10 is an observation on 2.5.1, not a contract.

## Existing documentation

- `services/site/src/docs/content/troubleshooting.mdx` has no section on recovery exhaustion.
- `CONTRIBUTING.md`: documentation PRs are exempt from the linked-issue check.
- Documentation style: `services/site/src/docs/AGENTS.md`.
