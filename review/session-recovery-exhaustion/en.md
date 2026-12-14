# Session recovery stopped after repeated restarts

If you see this message:

> Execution was interrupted repeatedly and will not be resumed automatically.

OpenCode has stopped automatically recovering an interrupted turn. This limit prevents endless recovery loops; the message does not explain why the server restarted.

In OpenCode 2.5.0 and 2.5.1, the default limit is **10 recovery attempts per turn**, not per session. An attempt is counted before recovery runs, so it does not necessarily mean that execution successfully resumed. On the next recovery attempt, OpenCode ends the interrupted turn instead of resuming it again.

## Diagnose the interruption

Check the [background service](https://opencode.ai/docs/troubleshooting/#check-the-background-service) and [logs](https://opencode.ai/docs/troubleshooting/#read-logs) for repeated server starts. Restart notices in the conversation can also help identify repeated interruptions.

A busy session or an unresponsive server alone does not mean that the recovery limit has been reached. Likewise, `opencode service status` reporting `stopped` does not establish that a running process is the managed service or that recovery has been exhausted.

## Continue safely

1. Resolve the server instability before continuing. Avoid repeated restarts without investigating the cause.
2. Review the saved conversation and verify the results of interrupted operations. A command, file change, or external request may have taken effect even if its result was not recorded.
3. Send a new message in the same session, for example: "Continue from the last verified step. Check whether interrupted operations already took effect before repeating them."
4. If you prefer a new session, provide the relevant task context and verified results explicitly.

Previously saved conversation data is not deleted by the recovery limit. Restarting OpenCode alone does not automatically resume the ended turn.

If the server continues restarting, [report an issue](https://opencode.ai/docs/troubleshooting/#report-an-issue) with relevant, sanitized logs.

