# PR draft (not published)

Title: `docs(troubleshooting): explain session recovery exhaustion`

Target file: `services/site/src/docs/content/troubleshooting.mdx` (new section, English only).

## Description

### Issue for this PR

Documentation PR; `CONTRIBUTING.md` exempts documentation from the linked-issue check. No issue is claimed.

### Type of change

- [ ] Bug fix
- [ ] New feature
- [ ] Refactor / code improvement
- [x] Documentation

### What does this PR do?

Adds a Troubleshooting section for the message "Execution was interrupted repeatedly and will not be resumed automatically."

It explains:

- what the message means: the same turn was resumed after server restarts until the default budget of 10 attempts was spent;
- why recovery stops: to avoid an endless resume loop;
- how to tell an exhausted recovery from a hang (`service status` is health-based, not PID-based);
- how to check for repeated server restarts in the log;
- what happens to history and the unfinished task, including at-least-once side effects;
- how to continue safely and what not to do.

The behaviour is verified in OpenCode 2.5.0 and 2.5.1. It does not describe features that do not exist (no manual resume button, no configurable user setting, no recovery state in the UI).

### How did you verify your code works?

- Read the implementation on tags `v2.5.0` and `v2.5.1`: `restart.ts` (message, budget, exhaustion), `store.ts` (durable counter and reset), `service/status.ts` (health-based status).
- Checked the current Troubleshooting page: it has no section on recovery exhaustion.
- Correlated one anonymized incident: 11 restart notices matched 11 server starts, roughly every two minutes, then the terminal message.
- No personal data, session IDs, local paths or logs are included.
- Mermaid diagrams were prepared for the KB/review package. The docs site does not render Mermaid in MDX, so the PR text avoids them; they can be added as SVG if maintainers want graphics.
- Translation impact: adding headings makes existing translations of this page stale; per the docs guide they fall back to English until updated. Maintainers should decide whether translations are updated in the same PR.
- The docs build has not been run yet for this draft; it will be run before publication.

### Checklist

- [ ] I have tested my changes locally (docs build pending before publication)
- [x] I have not included unrelated changes in this PR
