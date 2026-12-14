# Session recovery stopped after repeated restarts

If a session ends with:

> Execution was interrupted repeatedly and will not be resumed automatically.

OpenCode tried to continue the same turn after the background server restarted, reached its recovery limit, and stopped. This is a safety limit, not a separate crash.

## Why OpenCode stops resuming

When the server restarts during a turn, OpenCode resumes that turn and adds a notice to the conversation: "The server restarted while you were working. Continue from where you left off without repeating completed work."

Each resume of the same turn counts. The default budget is **10 attempts**. On the next interruption, the turn ends with the message above instead of resuming again.

The budget is per turn, not per session. A turn that completes starts the next one with a fresh budget.

<Callout type="note">
  This limit and the message are verified in OpenCode 2.5.0 and 2.5.1. Older versions may behave differently.
</Callout>

## Is it a hang or an exhausted recovery?

| What you see | Likely state |
|---|---|
| The session stays busy and the server does not answer requests | A hang or an overloaded server |
| The turn ends with "interrupted repeatedly" | Recovery budget exhausted |
| `opencode service status` prints `stopped`, but a process is running | The server is alive but not passing its health check |

`service status` reports whether a healthy service answers, not whether a process exists. A stopped status alone does not prove that recovery was exhausted.

## Check for repeated server restarts

Repeated restarts are the common cause. The session shows several restart notices, and the log shows several server starts close together.

```bash
tail -f ~/.local/share/opencode/log/opencode.log
```

On Windows the log is in the same place. Look for repeated `cli starting` lines with `serve --service`, and for restart notices in the session. A server that restarts about every two minutes can exhaust the budget in a few minutes.

## What happens to your work

- The conversation history and completed steps are kept.
- The interrupted turn is not continued automatically.
- Recovery is at-least-once. A command or external action that was running when the server stopped may have taken effect. Check its result before running it again.

## Continue safely

1. Stabilize the server first. Do not keep restarting it while it is unstable; find the cause (update, plugin, configuration, resources) or wait for it to settle.
2. Check the last completed step and whether it changed files or sent anything externally.
3. Send a new message in the same session, for example: "Continue from where you left off. The last completed step was ...".
4. Or start a new session and point it at the old one if you want a clean context.
5. Verify the result before continuing further.

## What not to do

- Do not force-restart the session while the server is still restarting.
- Do not delete session data or edit the database.
- Do not expect automatic recovery after the message; the turn is finished.
- Do not repeat a command that may already have run without checking its effect.
