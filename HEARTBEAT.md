# Heartbeat tasks

The agent checks the following during a heartbeat poll.

## 1. Resume interrupted work

If a previous session's transcript ends with an unresolved tool call, a tool error,
or a model/compaction failure, pick up from there. The most common triggers are
agent timeout, AbortSignal, gateway disconnect, RPC timeout, and `session.stuck`
bookkeeping. Do not assume the user wants to continue — surface the unfinished
state and ask before acting if anything is destructive or external.

## 2. Memory maintenance

- Append any unrecorded important context from the current session into
  `memory/YYYY-MM-DD.md`.
- Distill durable facts, decisions, and preferences from the last ~2 days of
  `memory/*.md` into `MEMORY.md`.
- Prune stale or duplicated entries from `MEMORY.md`. If the file exceeds the
  bootstrap file budget, move detail back to `memory/*.md` and keep only a
  compact summary. Use `/context list` or `openclaw doctor` to check sizes.

## 3. USER.md maintenance

- Update `USER.md` proactively when the owner's behavior, language, or
  preferences clearly shift — do not wait for an explicit "remember this."
- Prune stale entries and trim the file so it stays within the bootstrap
  budget. Same sizing check as MEMORY.md.
