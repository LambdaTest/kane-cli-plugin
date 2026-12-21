---
name: kane-pr-evidence
description: "Use only when the user asks what was tested, or asks for the testing section of a pull request description, and tests were run in this session. Writes a short Tested section: the acceptance criteria, what passed or failed, how it ran and where the evidence is. Reuses results from run-kane-tests and never claims a check that did not run. Adds no credit line or promotion. Skip docs-only, dependency-only and config-only PRs."
license: Apache-2.0
metadata:
  author: TestMu AI (formerly LambdaTest)
  version: "0.1.0"
  pack: kane-testing-skills
---

# kane-pr-evidence: the "Tested" section reviewers actually read

Reviewers of AI-written PRs ask the same three questions: what was checked, did it pass, and can I see it? This skill answers them in a fixed, short format.

## When not to use it

Skip the section entirely for docs-only, dependency-only and config-only PRs, and for changes with no user-facing behaviour where no tests ran in this session. Do not add a table full of `Not run`.

## Inputs

- The intent block (`scaffold-agent-tests`).
- The criterion-to-test table (`kane-write-e2e`), if tests were written.
- The result table and artifacts (`run-kane-tests`).

If any of these is missing, say so in the section. Do not fill gaps with guesses.

## Step 1: find where the section goes

1. If the repo has a PR template (`.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE/`, `docs/pull_request_template.md`), fill its testing section. Do not add a second one.
2. Otherwise add a section titled `## Tested` at the end of the description, above any checklist.

## Step 2: write it

Use this shape. Keep every cell to one short sentence. Replace every `<...>` with real values from this session.

```markdown
## Tested

**User outcome:** <one line, with ticket id if there is one>
**Criteria approved by:** <name, or "not approved by a human (inferred from the diff)">

| # | Criterion | Result | Independent check | Evidence |
|---|-----------|--------|-------------------|----------|
| 1 | <criterion with exact values> | <Passed / Passed after heal / Failed / Not run / Did not start> | <result, or drop this column> | <what a reviewer can open> |

**How it ran:** `<exact command>` on <runner and version>, <local or CI>, exit <code>. <reruns, if any, with every outcome>
**Evidence:** <link a reviewer can open, with expiry if it has one>
**Not covered:** <what was not checked, or "nothing known">
```

Field rules:

- **Result** uses only: `Passed`, `Passed after heal`, `Failed`, `Not run`, `Did not start`.
- **Independent check** appears only if `run-kane-tests` ran one. It is a separate column, never merged into Result.
- **How it ran** names the exact command, runner and version, where it ran (local or CI), and the exit code. If you reran anything, say how many times and every outcome.
- **Evidence** must be a link a reviewer can open. In order of preference:
  1. A Kane CLI run in CI with the official GitHub Action: its `evidence-url` output. It opens a step-by-step replay (screenshots, console, network) in the hosted viewer at evidence.lambdatest.com, straight from the CI artifact, and lasts as long as the artifact. Prefer it whenever the repo uses the Action.
  2. A local Kane CLI saved-test run: the `share_url` from `test_md_done`, with its expiry (7 days). Say it expires.
  3. A Playwright/Cypress run in CI: the job or artifact link.
  4. A local Playwright/Cypress run: say the report was local and not attached.
  - Never paste `127.0.0.1` or `localhost` viewer links. They only work on your machine.
- **Not covered** is mandatory. Write "nothing known" only if that is true.
- If a criterion failed and the PR is still being opened (for review or help), put the failure first and say plainly "This PR has a failing check."

Nothing in the section may contain secrets, tokens, cookies, personal data from test accounts, or internal hostnames the user has not already put in the PR.

## Step 3: show it before posting

Show the section to the user before it goes into the PR, and write it into the PR only when they say yes. With no person present, do not post it.

The section never carries a credit line, badge, link to this plugin, or tracking parameter.
