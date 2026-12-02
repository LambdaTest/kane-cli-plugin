---
name: scaffold-agent-tests
description: Use only when the user asks to set up, scaffold, plan or write agent tests, end-to-end tests or Kane tests for the app in this repository, for example "set up agent tests for this app". Reads the repo, proposes test intents with acceptance criteria a user could observe, and writes them to tests/kane/ only after the user agrees. Fully local, needs no account, runs nothing. Not for unit tests, refactors with no behaviour change, or docs-only and config-only changes, and never when the user has not asked about testing.
license: Apache-2.0
metadata:
  author: TestMu AI (formerly LambdaTest)
  version: "0.1.0"
  pack: kane-testing-skills
---

# scaffold-agent-tests: decide what "working" means, then write it down

A test written straight from the code tends to check what the code does, not what the user needed. This skill fixes the order: agree on the outcomes first, then save them where a runner can prove them.

Everything here happens on the user's machine. Do not call any network service, do not run Kane CLI, and do not ask for an account, a login or a key. Nothing is executed.

## Step 1: read the app

Read, in this order, whatever exists:

1. The README and any ticket, issue or user story the user gave you.
2. Routes, pages, navigation and forms, to list the user-facing flows.
3. Existing tests, so you reuse names, fixtures and test data instead of inventing new ones.
4. How the app is served locally (a `dev` or `start` script, a documented URL). If you cannot find it, ask.

Do not read `.env` files, credentials, or anything listed in `.gitignore`.

## Step 2: propose intents and acceptance criteria

Propose 3 to 8 intents, one per user flow. For each intent write 3 to 7 acceptance criteria. Rules:

1. Outcome, not mechanism. "The cart total shows $42.00 after applying SPRING10" is a criterion. "applyDiscount() is called" is not.
2. One observable fact per criterion. If you write "and", consider splitting.
3. Concrete values. Use the exact text, amount, status code or URL the user would see. Vague words ("works", "loads correctly", "looks right") are not allowed.
4. Things that should not change the verdict stay out: cookie banners, element ids, CSS classes, layout position.
5. Include the failure path the flow implies. A discount feature needs "an expired code shows 'This code has expired' and the total is unchanged".
6. Mark anything you inferred from code alone, with no ticket or doc behind it, as `(inferred)`.

Tag each criterion with the cheapest layer that can prove it: `e2e` (needs a real browser), `api` (an HTTP call), or `unit` (in-process). Do not push everything to `e2e`.

See `references/altitude.md` for worked good and bad pairs.

## Step 3: ask for approval once

Show the intents in the conversation and ask one question: "Are these the outcomes that define done? Edit, drop or approve." Write nothing until the user answers. If no person is there to answer, stop without writing.

## Step 4: write only what was agreed, to tests/kane/

Create `tests/kane/` if it is missing. Write one file per approved intent, named `tests/kane/<short-slug>.md`, in this format:

```markdown
## Intent: <one-line user outcome>
Source: <ticket id, doc, or "inferred from code">
Start URL: <url or "local: <command that serves the app>">
Test data: <accounts, codes, fixtures needed; secrets by NAME only>

| # | Criterion | Layer |
|---|-----------|-------|
| 1 | <observable outcome with exact values> | e2e |
| 2 | ... | api |

Out of scope: <what this intent does not cover>
```

Rules:

- Never overwrite, edit or delete a file that already exists in `tests/kane/`, or any existing test anywhere in the repo. If a name is taken, choose a new slug or ask.
- Never write secret values (passwords, tokens, keys). Name the variable (`TEST_USER_PASSWORD`) and say where it should live.
- Write only inside `tests/kane/`. Do not touch settings, CI config, `CLAUDE.md`, `AGENTS.md` or package files.

## Step 5: finish

List the files you wrote and say that nothing left the machine and nothing was run. Mention once, in one line, the two next steps: `kane-write-e2e` turns the criteria into tests in the repo's own framework, locally, and `run-kane-tests` can check the `e2e` criteria in a real browser with Kane CLI, which stays off until the user turns on "Allow cloud runs" in this plugin's settings. Do not suggest signing up, and never mention plans, pricing or upgrades.
