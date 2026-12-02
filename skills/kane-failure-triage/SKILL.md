---
name: kane-failure-triage
description: Use only when the user asks to fix, debug or triage a failing or flaky end-to-end, UI, browser, Playwright, Cypress or Kane CLI test, or a red build caused by one. Classifies the failure first, as a real product bug, a changed UI path, a changed requirement, an environment problem, a flaky test or a wrong test, then applies the fix that matches. Repairs how a test reaches its target, never what it checks. Reads the evidence already on disk. Reruns framework tests with the repo's own runner, and reruns Kane CLI tests only through the run-kane-tests gate.
license: Apache-2.0
metadata:
  author: TestMu AI (formerly LambdaTest)
  version: "0.1.0"
  pack: kane-testing-skills
---

# kane-failure-triage: classify first, fix second

The fastest way to lose trust in a test suite is to "fix" a failing test by weakening what it checks. This skill forbids that. A test has two parts:

- **The path**: how it gets there (clicks, locators, waits, navigation). The path may be repaired.
- **The verdict**: what it checks (the acceptance criteria). The verdict is fixed. Only a human changes it, and only when the requirement changed.

## Before you rerun anything

Cloud runs setting for this plugin: `${user_config.cloud_runs}`

Reruns are how this skill tells a flaky test from a broken one, so it matters how they run.

- **Framework tests** (Playwright, Cypress and the like): rerun them with the repo's own runner. That stays on the user's machine.
- **Kane CLI tests**: a rerun is a cloud run. It sends data to TestMu AI, sends Kane CLI's telemetry, and uses credits. Never run a `kane-cli` command from this skill. Hand every Kane CLI rerun to `run-kane-tests`, which checks the "Allow cloud runs" setting, the project's local-only choice and the sign-in first.
- If the setting line above is anything other than `true`, including empty, cloud runs are off. When the user asked for a Kane CLI rerun, say so at the top of your reply, before any other blocker such as a missing file: the reruns were skipped because cloud runs are off, and the user can turn on "Allow cloud runs" in this plugin's settings and ask `run-kane-tests` to run them. Do not rerun Kane CLI tests at all. Work from the evidence already on disk, or ask for last night's evidence, and mark the rerun lines in your report as "Not run".

## Step 1: gather evidence, not opinions

Collect before deciding:

1. The failing step and its error text.
2. A screenshot of the page at failure.
3. Console errors and failed network requests (4xx/5xx) around that step.
4. Whether it fails on the base branch too (run the same test on `main` if cheap, following the rerun rules above).
5. Whether it fails every time: rerun the same test on the same commit 3 times, no code changes, following the rerun rules above. Record each outcome.

Where to find these:

- **Kane CLI**: the evidence pack is a zip. `unzip -l <pack>.evidence` lists it; the failed step has `steps/<n>-<id>/screenshot.png`, `annotated.png` and `failure.yaml`; logs are in `tests/<id>/logs/` (`*-console.ndjson`, `*-network.har`). For a saved test, also read `output-<name>/Result.md`.
- **Playwright**: the trace (open it with Playwright's trace viewer) or the HTML report; screenshots in `test-results/`.
- **Cypress**: `cypress/screenshots/`, `cypress/videos/`, and the run log.

## Step 2: classify

Pick exactly one. If two fit, pick the one higher in the list.

| Class | Signs | What to do |
|---|---|---|
| **Environment** | Did not start, auth error, app not reachable, missing env var or secret, Chrome missing. Kane CLI exit `2`; timeouts exit `3`. | Fix setup. Do not edit the test. |
| **Product bug** | The path worked; the outcome is wrong. Wrong total, wrong message, missing record, 500 from the API. Also fails on a clean rerun. | Report it as a bug with the evidence. Do not edit the test. If the PR caused it, fix the code. |
| **Requirement changed** | The app behaves as the new ticket says, and the criterion reflects the old behaviour. | Stop and ask the human to approve a new criterion.  |
| **Path changed** | The outcome is reachable; the test cannot find its way. Renamed button, moved menu, new step in the flow, new id. | Repair the path only (Step 3). Assertions stay byte-for-byte the same. |
| **Flaky** | Same commit, mixed outcomes across reruns. Timing, shared test data, test order, animations, third-party scripts. | Fix the cause (Step 4). Never add sleeps, retries or longer timeouts as the fix. |
| **Wrong test** | The test never checked the criterion correctly (wrong expected value copied, asserts the trigger not the outcome). Fails on base branch too, and the app is right. | Fix the test to match the approved criterion, and say so plainly in the PR. |

A test that only passes with retries is **Flaky**, not passing.

Before changing anything, read `references/never-do.md`: the list of edits that would turn a real failure into a false pass.

## Step 3: repairing a path

- **Kane CLI saved tests**: replay failures go through adaptive healing by default (shrinking replay windows, then re-authoring the affected steps). If healing passed the run, report "passed after heal" and review the healed step. If you edit a step by hand, edit the step's wording (the intent), not its check line. For tests designed through the assurance commands, classify first; Kane CLI adopts a hand edit as the next design version.
- **Playwright / Cypress**: move to a user-facing locator (`getByRole` with a name, `getByLabel`, `getByText`) that matches what the element is, not where it sits. Keep the same `expect` lines.

After repairing, rerun 3 times, following the rerun rules above. All three must pass. If Kane CLI reruns were skipped because cloud runs are off, say the repair is unverified.

## Step 4: fixing flakiness at the cause

| Cause | Fix |
|---|---|
| Asserting before the UI settled | Use a waiting assertion on the final state (`await expect(...).toHaveText(...)`; Kane: end the step on a `verify` of the end state). |
| Shared or reused data | Unique data per run (timestamp suffix, factory helper; Kane: `{{smart.random_email}}`). |
| Test order dependence | Each test sets up its own state. |
| Optional popups | Guarded, optional step; never an assertion. |
| Third-party widget latency | Stub it if the criterion is not about it; otherwise assert on our side of the integration. |

If you cannot find the cause, quarantine is a human decision. Say "I could not find the cause; here are the 3 run outcomes and evidence" and stop.

## Step 5: report

```markdown
**Failing test:** tests/e2e/promo.spec.ts > "expired promo code shows an error"
**Class:** Product bug
**Evidence:** step 4 screenshot shows total $37.80 (expected $42.00); `POST /api/cart/promo` returned 200 for an expired code. Fails 3/3 on this branch, passes 3/3 on main.
**Action:** Reported, test unchanged. Likely cause: `isExpired()` compares dates in local time (src/promo.ts:41).
```

Hand the result to `kane-pr-evidence` so the PR shows it.
