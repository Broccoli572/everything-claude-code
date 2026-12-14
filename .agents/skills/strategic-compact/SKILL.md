---
name: strategic-compact
description: Assess context pressure and prepare a concise handoff during long sessions or phase changes.
origin: ECC
---

# Strategic Compact Skill

Use the host's actual remaining context, the work still to do and the cost of losing state. A phase boundary is an opportunity to review context. Avoid interrupting a tightly coupled edit or an active reproduction.

## Handoff

1. Summarize the goal, user constraints, decisions, relevant paths, pending edits and unresolved failures. Include the last verified result and next check. Exclude secrets.
2. Confirm how this host preserves state. Do not assume a particular task list, memory file, hook or command exists. Persist notes only where authorized.
3. Compact if supported and useful. Afterward, check the current working tree and any changed inputs before resuming.

## Optional Claude Code hook

Only when installed, trusted and enabled, the example `suggest-compact.js` hook uses the following reminder schedule. Tool counts are hints and do not measure the available context.

1. **Tracks tool calls** — Counts tool invocations in session
2. **Threshold detection** — Suggests at configurable threshold (default: 50 calls)
3. **Periodic reminders** — Reminds every 25 calls after threshold

## Hook Setup

Claude Code configuration example for an explicitly requested setup:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit",
        "hooks": [{ "type": "command", "command": "node ~/.claude/skills/strategic-compact/suggest-compact.js" }]
      },
      {
        "matcher": "Write",
        "hooks": [{ "type": "command", "command": "node ~/.claude/skills/strategic-compact/suggest-compact.js" }]
      }
    ]
  }
}
```

## Configuration

Environment variables:
- `COMPACT_THRESHOLD` — Tool calls before first suggestion (default: 50)

## Related

- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) — Token optimization section
- Memory persistence hooks — For state that survives compaction
- `continuous-learning` skill — Extracts patterns before session ends
