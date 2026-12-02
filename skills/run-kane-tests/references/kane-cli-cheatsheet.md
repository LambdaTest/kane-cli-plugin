# Kane CLI cheatsheet for run-kane-tests

Written against the Kane CLI 0.10.14 documentation. Every `kane-cli` command, including `--version` and `whoami`, sends Kane CLI's usage telemetry, and it cannot be switched off. Run none of them until the gate in the skill has passed.

## Ready check

| Command | Meaning |
| --- | --- |
| `command -v kane-cli` | Is Kane CLI installed |
| `kane-cli --version` | Version; this plugin was written against the 0.10.14 documentation |
| `kane-cli whoami` | Exit 0 signed in. Exit 1 not signed in. Exit 3 could not verify the sign-in. |

Sign-in is `kane-cli login --oauth`, approved by the user in their browser. This plugin uses no other sign-in method.

## Run

| What | Command |
| --- | --- |
| One check | `kane-cli run "<objective ending in verify ...>" --agent --headless --timeout 300` |
| A saved test | `kane-cli testmd run <path>_test.md --agent --headless` |
| Open evidence locally | `kane-cli evidence serve <pack.evidence>` (local server) |

## Exit codes

`0` passed. `1` failed. `2` did not start (setup or sign-in; nothing ran). `3` timed out or was cancelled.

## Completion events on stdout

- `run`: `run_end` with `status`, `summary`, `duration`, optional `test_url`.
- `testmd run`: `test_md_done` with `overall_status`, `duration_s`, `session_id`, optional `share_url`.

## Where results land

- Evidence pack path: the stderr line `evidence: view locally with kane-cli evidence serve <path>`.
- Saved tests: `output-<name>/Result.md` next to the test, and a pack in `.testmuai/evidence/` in the project.
- Every run: a pack under `~/.testmuai/kaneai/sessions/`.

## Objective rules

- Every objective needs a start URL, in the text or via `--url`.
- End every flow with a `verify` or `assert` on the resulting state.
- Keep one objective under about 15 steps. Split longer flows.
- Put secrets in a variables file with `"secret": true`. Never inline them.
