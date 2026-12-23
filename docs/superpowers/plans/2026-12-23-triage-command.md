# Triage Command Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** An optional `triageCommand` config key that `omabackup open --report` (the popup's Triage button) runs in a terminal in the data repo instead of the `less` pager.

**Architecture:** `config.sh` learns the key (known, no default). `cmd_open` in `lib/widget.sh` checks it when `--report` is given: present means validate and launch it as argv through the same terminal launcher and `setsid -f` path the pager uses; absent means today's pager. QML is untouched.

**Tech Stack:** bash (`set -euo pipefail`), jq, the black-box suite `tests/engine.test.sh`, `tests/lint.sh`.

**Spec:** `docs/superpowers/specs/2026-12-23-triage-command-design.md`

## Global Constraints

- Invariant 1: the value reaches the launcher as an argv array read with jq; no `eval`, no `bash -c`, no word splitting of a string.
- Invariant 4/5: under `--json` exactly one JSON object; refusal exits 1 with `ok:false`.
- Invariant 8: no em dashes in README, CHANGELOG, messages, commit text.
- Key absent: behaviour byte-for-byte as today (group 59 must still pass).
- Bad shape refuses; never falls back to the pager.
- Errexit discipline (AGENTS.md): expected non-zero commands only left of `||` or inside an `if` condition.

## Review Focus

1. An element containing a space or a newline (`["sh", "-c", "a b"]`-style, or `"x\ny"`): must arrive as one argv element, not split. Test: element `"two words"` lands as one line in the faked launcher's argv dump.
2. `triageCommand: null`: treat as absent (pager), matching how `cfg` already treats null. Test in Task 1.
3. A config key typo such as `triageComand`: the existing near-miss check must die on it, which needs the key in `CONFIG_KNOWN`. Test in Task 1.
4. No drift report yet (`manifests/drift.txt` missing) with the key set: the command still runs (the precondition is the pager's only). Test in Task 1.
5. Command not found on PATH: not checked by us; the terminal shows the shell's error. Accepted, noted in README, no test.

---

### Task 1: `triageCommand` in config and `open --report`, with tests and docs

**Files:**
- Modify: `lib/config.sh:85` (`CONFIG_KNOWN`)
- Modify: `lib/widget.sh` `cmd_open` (around lines 622-665)
- Modify: `tests/engine.test.sh` (new group 116, after group 115)
- Modify: `README.md` (config table ~line 336-357; dependency table row at line 240-241)
- Modify: `CHANGELOG.md` (`## [Unreleased]`, `### Added`)

**Interfaces:**
- Consumes: `CFG_JSON` (set by `config_load`), `widget_reply`, `widget_reply_fail`, `have`, `DATA_REPO`.
- Produces: config key `triageCommand`, a JSON array of non-empty strings; success reply human text `ran the triage command in a terminal`, JSON `{"ok":true}`.

- [ ] **Step 1: Write the failing test group 116**

Same fixture pattern as group 59 (`mk_fixture g116; seed_home`, fakebin launcher that writes `"$@"` one per line to `$T/open.argv`, fake `less`, poll for the file up to 5 s). Write the key into `$OMABACKUP_CONFIG` with `jq --argjson v '<value>' '.triageCommand = $v'` into a temp file under `$T`, then move it back. Assertions:

```bash
# set, with a multi-word element
eq  "triageCommand: accepted"      "$(... open --report --json | jq -r .ok)" "true"
has "runs the first word"          "$(cat "$T/open.argv")" "^mytool$"
has "an element with a space stays one argument" "$(cat "$T/open.argv")" "^two words$"
eq  "no pager when it is set"      "$(grep -c '^less$' "$T/open.argv" || true)" "0"
eq  "human line"                   "$(... open --report 2>/dev/null)" "ran the triage command in a terminal"
# runs with no drift report yet: rm "$FR/manifests/drift.txt" first
eq  "no drift report needed"       "$(... open --report --json | jq -r .ok)" "true"
# null means absent
has "null keeps the pager"         "$(cat "$T/open.argv")" "^less$"
# bad shapes: '"mytool"', '[]', '[""]', '[1]' each
eq  "bad shape <v>: refused"       "$(... open --report --json | jq -r .ok)" "false"
has "bad shape <v>: names the key" "$(... open --report --json)" "triageCommand"
eq  "bad shape <v>: exit 1"        "<rc>" "1"
# typo
eq  "triageComand is a typo, refused" "$(... status --json | jq -r .ok)" "false"
```

`...` is `env PATH="$T/fakebin:$PATH" HOME="$FH" "$CLI"` as in group 59. Use the value `["mytool","two words"]` for the set case.

- [ ] **Step 2: Run it and see it fail**

Run: `OMABACKUP_TEST_GROUP=116 bash tests/engine.test.sh`
Expected: FAIL on "triageCommand: accepted" path assertions (the pager runs instead) and on the typo assertion (key unknown, warned not refused).

- [ ] **Step 3: Implement**

- `lib/config.sh`: append `"triageCommand"` to `CONFIG_KNOWN`. Do not add it to `CONFIG_DEFAULTS`. Add one README-style line to the comment block only if one exists for the neighbours.
- `lib/widget.sh` `cmd_open`, `--report` branch, before the drift.txt precondition: read the key with `jq -c '.triageCommand // empty' <<<"$CFG_JSON"`. If non-empty, validate with `jq -e 'type=="array" and length>0 and all(.[]; type=="string" and length>0)'`; on failure `widget_reply_fail "triageCommand must be a non-empty list of non-empty strings, e.g. [\"tool\", \"arg\"]"; return 1`. On success fill `cmd` with `mapfile -d '' -t cmd < <(jq -j '.triageCommand[] | . + "\u0000"' <<<"$CFG_JSON")` and skip the drift.txt and `less` checks. Otherwise the existing pager path unchanged. The launch line is shared. Final reply: `widget_reply '{"ok":true}' "ran the triage command in a terminal"` when the key was used.
- Update the comment above `cmd_open` with one sentence on `triageCommand`.

- [ ] **Step 4: Run the group, group 59, and the full suite**

Run: `OMABACKUP_TEST_GROUP=116 bash tests/engine.test.sh && OMABACKUP_TEST_GROUP=59 bash tests/engine.test.sh`
Expected: all ok, 0 failed.
Run: `bash tests/engine.test.sh` then `bash tests/lint.sh`
Expected: 0 failed; lint clean.

- [ ] **Step 5: Docs**

- README config table: a row after `shellNag`:
  `triageCommand    unset; a list such as ["tool", "arg"] that the popup's Triage button runs in a terminal in the data repo instead of the drift report pager. A wrong shape refuses; a command that is not installed fails in that terminal`
- README dependency rows 240-241: one clause that `triageCommand` replaces the pager when set (so `less` is then not needed by the button).
- CHANGELOG `[Unreleased]`: add `### Added` with one line: `triageCommand: an optional config key the popup's Triage button runs in place of the drift report pager, so triage can open your own tool.`
- Run `bash tests/lint.sh` again (it checks README sections). Grep the diff for the em dash character: none.

- [ ] **Step 6: Commit**

```bash
git add lib/config.sh lib/widget.sh tests/engine.test.sh README.md CHANGELOG.md docs/superpowers/specs/2026-12-23-triage-command-design.md docs/superpowers/plans/2026-12-23-triage-command.md
git commit -m "feat: triageCommand lets the Triage button run your own tool instead of the pager"
```

### Task 2: Ship and use it

- [ ] **Step 1:** Push the branch, open the PR against `main` (body: what and why, test counts, not verified in a live session yet). Request one Codex review (`codex-review` skill): it runs a command from config.
- [ ] **Step 2:** `scripts/dev-install.sh --enable`, then add `"triageCommand": ["claude", "/backup-triage"]` to `~/.config/omabackup/config.json`, restart the shell, press Triage in the popup: a terminal opens in `~/projects/hp-laptop-config` running Claude with the skill.
- [ ] **Step 3:** After the review is handled and merged, update the memory note `backup-triage-skill.md` (button now launches the skill) and the Wave 6 paragraph in `~/.claude/plans/we-have-made-an-humble-whisper.md` (built in Backstop as PR #N; bring it to Breno's Phase 4 issue as the reference).
