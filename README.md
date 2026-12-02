# Kane CLI Agent Tests

A plugin for Claude that sets up agent tests for your app and, if you choose, runs them in a real browser with [Kane CLI](https://github.com/LambdaTest/kane-cli) from TestMu AI (formerly LambdaTest). It packages the kane-testing-skills pack as one plugin.

Say "set up agent tests for this app". Claude reads the repo, proposes test intents with acceptance criteria, and writes the ones you approve to `tests/kane/`. That part is fully local and needs no account.

| Skill | What it does | Leaves your machine | Needs an account |
| --- | --- | --- | --- |
| `scaffold-agent-tests` | Proposes intents and acceptance criteria, writes approved ones to `tests/kane/`, never overwrites existing tests | Nothing | No |
| `kane-write-e2e` | Writes tests for approved criteria in the framework your repo already uses | Nothing | No |
| `run-kane-tests` | Runs tests with your repo's own runner, or, once you allow it, runs the criteria in a real browser with Kane CLI | Nothing with your own runner. With Kane CLI, see the table below. | Only for Kane CLI runs |
| `kane-failure-triage` | Classifies a failing or flaky test before touching it, and never weakens what it checks | Nothing | No |
| `kane-pr-evidence` | Writes the Tested section of a pull request from real results, with no credit line | Nothing. It shows you the section before it goes into the PR. | No |

All five skills act only when you ask about tests. The plugin ships no hooks and no MCP server, changes no settings or permissions, and asks for no tool permissions.

## What this plugin sends, and where

| When | What is sent | Where |
| --- | --- | --- |
| Scaffolding, writing tests, triage, PR section, runs with your own runner | Nothing. Files are read and written on your machine. | Nowhere |
| Signing in with `kane-cli login --oauth` | You sign in on the TestMu AI page in your own browser. Kane CLI stores the tokens on your machine. | `auth.lambdatest.com`, `accounts.lambdatest.com` [CONFIRM] |
| A cloud run | The text of each check, the pages the browser visits, and screenshots of them | `kaneai-api.lambdatest.com`, `api.lambdatest.com` [CONFIRM] |
| A cloud run | The run's steps and results, saved to your TestMu AI account as a Test Manager test case. Kane CLI has no option to skip this. | TestMu AI Test Manager (`test-manager-api.lambdatest.com`) [CONFIRM] |
| A cloud run | Browser console and network logs. These can include tokens or other secrets your app puts in requests. | Sealed into an evidence pack on your machine, and uploaded with the test case to TestMu AI Test Manager. Opening a pack with `kane-cli evidence serve` loads the viewer page from `evidence.lambdatest.com` in your browser. The pack itself is read from your machine and is not uploaded to the viewer. |
| A cloud run | Your TestMu AI account name and email, recorded in the evidence pack | TestMu AI Test Manager, with the pack |
| Any Kane CLI command | Kane CLI's own usage telemetry, used for agent health monitoring: command start and end events, error codes, and a machine id before you sign in. It is always on and cannot be switched off. | `v16-sumo.lambdatest.com` [CONFIRM: host and full field list] |
| Starting Kane CLI | A version check, once every 24 hours | The public npm registry |

The plugin itself has no telemetry and makes no network calls. It is Markdown read by Claude. Kane CLI does have telemetry, as the table says, so the plugin runs no Kane CLI command at all until you have turned cloud runs on.

TestMu AI keeps test runs, with their steps, screenshots, evidence packs and logs, for 30 days. Share links to a run expire after 7 days.

## What it writes on your machine

- `tests/kane/<slug>.md`: one file per approved intent. Existing files are never overwritten.
- Test files in your repo's own test folder, when you ask `kane-write-e2e` for them.
- `tests/kane/.kane-cli-testmu.yml`: only if you choose "Keep tests local only".
- Kane CLI, when you run it, writes evidence packs under `~/.testmuai/` and `.testmuai/` in the project.

## Credentials

The plugin never sees your credentials. You sign in to Kane CLI yourself with `kane-cli login --oauth`, in your browser. The plugin does not read any credential from your environment or your files, and it will not accept a key pasted into chat.

## Turning cloud runs on

Cloud runs are off when you install the plugin. When you ask for a run, Claude shows the list of what a run sends and three choices: open signup in the browser, "I already have an account", or keep tests local only. To allow runs, turn on "Allow cloud runs" in this plugin's settings and sign in. "Keep tests local only" is remembered for the project, so you are not asked every session.

Claude never fills in the signup form for you, and the plugin never shows upgrade prompts.

The signup link carries three tags so TestMu AI can count signups that came from this plugin: `utm_source=claude-directory`, `utm_medium=plugin` and `utm_campaign=kane-cli-testmu`. It carries nothing about you, your app or your repo.

## Requirements

- Scaffolding works anywhere the plugin loads.
- Running tests needs a real terminal.
- Kane CLI runs need a real terminal with network access, Google Chrome, and Kane CLI.
- Kane CLI is installed by you. The plugin does not install it:

```
npm install -g @testmuai/kane-cli
```

Node.js 18 or later. Written against the Kane CLI 0.10.14 documentation. Runs use KaneAI credits from your TestMu AI account. New accounts get 10,000 free credits, applied at signup and valid for 7 days.

## Install

Find "Kane CLI Agent Tests" in Claude's plugin directory and add it.

In Claude Code you can also install it straight from this repository:

```
/plugin install kane-cli-testmu --marketplace LambdaTest/kane-cli-plugin
```

## Other Kane plugins

TestMu AI publishes two other things for Kane CLI. This plugin is separate from both.

- The `kane-cli` skill teaches an agent every Kane CLI command. It has no cloud-run switch.
- `kane-qe` shows Kane CLI runs live inside Claude Code. With its "After Claude changes code" setting on `auto`, it asks Claude to run Kane CLI tests on its own. That is kane-qe's setting, and the "Allow cloud runs" switch in this plugin does not control it. Set kane-qe to `offer` or `off` if you want every run to wait for you.

## Support

Plugin issues: https://github.com/LambdaTest/kane-cli-plugin/issues

Kane CLI itself: https://github.com/LambdaTest/kane-cli/issues

## License

Apache-2.0. See `LICENSE`.
