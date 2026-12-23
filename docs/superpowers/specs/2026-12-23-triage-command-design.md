# Triage command: let the Triage button run your own tool

Date: 2026-12-23. Size: a small change.

## Intent

Since the 2026-09-04 public rewrite, the popup's Triage button (and `t`)
runs `omabackup open --report`, which opens the drift report in `less`. The
owner triages drift with an agent (a Claude Code skill), and used to reach it
from that button. They want one click from the badge to that tool again,
without the plugin naming any particular agent.

## Goals

- An optional config key, `triageCommand`, that the Triage action runs in a
  terminal inside the data repo instead of the pager.
- Unset (the default) changes nothing: stock installs keep the pager.

## Non-goals

- No new button, no new QML launch path, no Claude-specific code or copy.
- No change to `open` without `--report`, or to `open --remote`.

## Anti-goals

- A shell string, `eval` or `bash -c` anywhere (Invariant 1).
- A bad value that silently falls back to the pager, so the user thinks
  their tool ran.

## Approaches

1. **Config key read by `open --report` (picked).** The engine already owns
   the terminal launch; QML keeps calling `omabackup open --report`. Smallest
   change, and QML still launches only `omabackup` (Invariant 1).
2. A new `open --triage` verb wired to a second button. More UI for the same
   result, and stock users would see a button that does nothing.
3. Propose it to brenoperucchi/omabackup only. Respects "new work goes
   there", but the button on this machine stays a pager until his Phase 4
   lands. Chosen instead: build here, then point him at it.

## Design

- `lib/config.sh`: add `triageCommand` to `CONFIG_KNOWN`; not in
  `CONFIG_DEFAULTS` (absent means stock). Value is a JSON array of non-empty
  strings, e.g. `["claude", "/backup-triage"]`.
- `lib/widget.sh` `cmd_open --report`: if `triageCommand` is present, read it
  as argv with `jq` (never word-split from a string) and launch
  `<terminal launcher> <argv...>` with the data repo as the working directory,
  the same `setsid -f` path the pager uses. Reply
  `ran the triage command in a terminal`. If absent, today's pager path.
- Wrong shape (not an array, empty array, a non-string or empty element):
  `widget_reply_fail` naming the key and the expected shape, exit 1. No
  fallback to the pager. The check lives in `cmd_open`, so a bad value never
  stops the snapshot or any other verb.
- The no-drift-report precondition stays for the pager only; a triage tool
  may want to run its own scan.
- Tests: extend group 59's pattern with a new group: key set runs the argv
  (asserted through the faked launcher), key absent still runs `less`, three
  bad shapes refuse with exit 1 and `ok:false`.
- README: one row in the config reference and one sentence where Triage is
  described. No CHANGELOG edit beyond the repo's usual `[Unreleased]` line.

## Left to the builder

Exact refusal wording; where in the README the sentence sits; group number.
