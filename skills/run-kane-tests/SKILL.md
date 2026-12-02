---
name: run-kane-tests
description: Use only when the user asks to run, execute, verify or check end-to-end tests, agent tests or the criteria in tests/kane/. Runs tests written in the repo's own framework with the repo's own runner, locally. Runs Kane CLI checks in a real browser only after checking that cloud runs are allowed in this plugin's settings and that the user is signed in, and after showing exactly what a run sends. Reports a verdict only from real evidence. Needs a real terminal; Kane CLI runs also need network access. Not for writing tests, not for unit tests, and never when the user has not asked to run tests.
license: Apache-2.0
compatibility: The repo-runner path needs only a real terminal and the repo's own runner. The Kane CLI path needs network access, Node 18+, Google Chrome, Kane CLI installed by the user, and a TestMu AI account the user signs in to themselves.
metadata:
  author: TestMu AI (formerly LambdaTest)
  version: "0.1.0"
  pack: kane-testing-skills
---

# run-kane-tests: run it, then report only what the evidence shows

The one rule: the verdict comes from the runner, never from you. A check passed when Kane CLI exited with success and left a result you can point to. If nothing ran, the result is "Not run", and you say why.

Cloud runs setting for this plugin: `${user_config.cloud_runs}`

## Step 0: choose the runner

- Tests written in Playwright, Cypress or another framework (for example by `kane-write-e2e`): run them with the repo's own runner, locally. Nothing in that path touches TestMu AI. Go to "Repo runner path" at the end of this skill, then Step 4.
- Kane CLI checks (the `e2e` criteria in `tests/kane/`, or `_test.md` files): these are cloud runs. Go to Step 1.
- If the user chose local only for this project, or cloud runs are off, and the repo has no test framework: say the criteria stay as files, and stop.

## Step 1: the gate

Cloud runs are allowed only when all three are true:

1. The setting above is `true`. Any other value, including an empty one, means cloud runs are off. Tell the user they are off, not what the value was.
2. `tests/kane/.kane-cli-testmu.yml` does not contain `cloud_runs: local-only`.
3. `kane-cli whoami` exits 0 (installed and signed in).

Check them in this order and stop at the first one that fails. Every `kane-cli` command except help and version sends Kane CLI's usage logs, and `whoami` is one of them. They cannot be switched off. So do not run any `kane-cli` command while point 1 or point 2 fails. To see whether Kane CLI is installed without running it, use `command -v kane-cli`.

If the file in point 2 says local only, stop: remind the user they chose local only for this project and that their tests stay as files. Do not ask again in this project unless the user asks to change it.

If all three are true, go to Step 3. Otherwise go to Step 2.

You must not get past this gate any other way. Do not change this plugin's settings or any settings file. Do not read a credential from the environment or from any file. Do not answer the choices in Step 2 yourself: if there is no reply from the user, stop.

## Step 2: show what a run sends, then three choices

Show this list word for word:

> A Kane CLI cloud run sends the following to TestMu AI:
> - the text of each check you run
> - the pages the browser visits during the run, and screenshots of them
> - the run's steps and results, saved to your TestMu AI account as a Test Manager test case (Kane CLI has no option to skip this)
> - browser console and network logs for the run, which can include tokens or other secrets your app puts in requests
> - your TestMu AI account name and email
>
> - Kane CLI's usage logs on every command except help and version: command start and end events and error codes. Before you sign in they are anonymous and carry a machine id.
> - Runner and agent telemetry during the run, and one analytics event when it completes.
> - None of the logs or telemetry above can be switched off.
> - TestMu AI's servers use third-party AI model providers to plan and check each step of the run.
>
> The full table, with destinations, is in this plugin's README.

Then offer exactly these three choices and wait for the user:

1. **Open signup in the browser.** The user opens https://www.testmuai.com/kane-cli/?utm_source=claude-directory&utm_medium=plugin&utm_campaign=kane-cli-testmu themselves and creates the account there.
2. **I already have an account.** The user turns on "Allow cloud runs" in this plugin's settings if it is off, then runs `kane-cli login --oauth` and approves the request in their browser.
3. **Keep tests local only.** Write `cloud_runs: local-only` to `tests/kane/.kane-cli-testmu.yml` and stop.

Rules:

- Never fill in a signup or login form, and never approve the browser request, on the user's behalf.
- Never ask for, accept or type a username, password or access key in chat. If the user pastes one, tell them to rotate it and to use `kane-cli login --oauth`.
- If Kane CLI is not installed, do not install it. Show `npm install -g @testmuai/kane-cli` (Node.js 18 or later) and let the user run it.
- If `whoami` exits 3, say Kane CLI could not reach TestMu AI and stop. Do not suggest signing in again.
- Add nothing to the signup link. No repo name, app name, URL or any detail about the user's project.
- No upgrade prompts. Never mention plans, pricing or upgrades.

## Step 3: run

Make sure the app is reachable at the intent's Start URL. For each `e2e` criterion in the intent files the user asked for, write one plain-English objective from the criterion text and run it:

```bash
kane-cli run "<objective ending in verify ...>" --agent --headless --timeout 300
```

For a saved test the repo already has:

```bash
kane-cli testmd run <path>_test.md --agent --headless
```

Run only what the user asked for. Do not add flags that share, publish or export results. Objective rules and the result fields are in `references/kane-cli-cheatsheet.md`.

Read the result in this order: the exit code (`0` passed, `1` failed, `2` did not start, `3` timed out or cancelled), then the completion event on stdout, then the evidence pack path on stderr.

## Repo runner path (local)

Use what the repo already runs, in this order:

1. A script in `package.json`, `Makefile`, `justfile` or the CI config that runs E2E tests (`test:e2e`, `e2e`, `playwright`). Prefer it: it carries the repo's env and setup.
2. The framework's own test command from the repo's installed dependencies, scoped to the new or changed test files.
3. If the app must be running first, start it the way the repo documents and wait until the URL responds.

Do not install a framework or any package without the user's yes. Read the result from the exit code and the runner's report, and note the path of the artifact it produces (HTML report, trace, screenshots, JUnit XML).

### Optional independent check

The same agent wrote the code and the tests, so a passing test can share the code's blind spot. Only if the gate in Step 1 is already open (setting on, signed in, not local only), you may offer once per session: "Want an independent check? I'll write one Kane CLI check per e2e criterion from the criteria text, not from the test code." On yes, run it as in Step 3 and report it in its own column. If the gate is not open, do not mention Kane CLI here at all.

## Step 4: report

Report per criterion:

```markdown
| # | Criterion | Result | Evidence |
|---|-----------|--------|----------|
| 1 | Valid code shows -$4.20, total $37.80 | Passed | evidence pack path |
| 2 | Expired code shows error, total unchanged | Failed | step 4: total showed $37.80 |
| 3 | Code survives reload | Not run | blocked by #2 |
```

Add an "Independent check" column only if one ran.

Allowed results: `Passed`, `Passed after heal`, `Failed`, `Not run`, `Did not start`. Nothing else. No "should pass", "likely passes" or "verified by inspection".

Rules:

- A failed run is a result. Do not edit an intent or a test to turn it green.
- Do not rerun a failing check until it passes and report only the pass. If you reran, report every attempt.
- Evidence packs hold console and network logs. Never paste their contents, or any secret, token or cookie, into chat. Do not share or upload a pack unless the user asks.
- If a run stops because of credits or plan limits, quote the Kane CLI message and stop.
