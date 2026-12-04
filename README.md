# Kane CLI Agent Tests

Testing skills for your coding agent. This plugin for Claude plans, writes, runs and triages end-to-end tests for your app, then reports what was tested and what was not. All of that works on your machine with no account. If you choose, Claude can also run the checks in a real browser with [Kane CLI](https://github.com/LambdaTest/kane-cli) from TestMu AI (formerly LambdaTest). It packages the kane-testing-skills pack as one plugin.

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
| Signing in with `kane-cli login --oauth` | You sign in on the TestMu AI page in your own browser. Kane CLI stores the tokens on your machine. | `accounts.lambdatest.com` (sign-in page), `auth.lambdatest.com` (sign-in and account API) |
| A cloud run | The text of each check, the pages the browser visits, and screenshots of them | `kaneai-api.lambdatest.com` (the Kane agent), `api.lambdatest.com` (media upload and share links) |
| A cloud run | The run's steps and results, saved to your TestMu AI account as a Test Manager test case. Kane CLI has no option to skip this. | `test-manager-api.lambdatest.com` |
| A cloud run | Browser console and network logs, sealed into an evidence pack with your TestMu AI account name and email. These logs can include tokens or other secrets your app puts in requests. | Sealed on your machine, then uploaded with the test case to TestMu AI storage on Azure (`*.blob.core.windows.net`), through an upload link TestMu AI issues |
| A cloud run | Runner and agent telemetry for the run | `v16-sumo.lambdatest.com` |
| After a completed run | One session-completed analytics event | `test-backend.lambdatest.com` |
| Any Kane CLI command except help and version | Kane CLI's usage logs: command start and end events and error codes. Before you sign in they are anonymous and carry a machine id. They are always on and cannot be switched off. | `dd-proxy.lambdatest.com` |
| Starting Kane CLI | A version check, at most once every 24 hours, and the changelog. This is separate from the usage logs and can run on any Kane CLI start, help and version included. | `registry.npmjs.org`, `api.github.com` |
| Opening an evidence pack | The viewer page loads in your browser. The pack is read from your machine and is not uploaded to the viewer. | `evidence.lambdatest.com` |

During a run the browser also loads your own app, at the Start URL in the intent file.

The Kane agent runs on TestMu AI's servers, which use third-party AI model providers to plan and check each step. That processing is covered by the TestMu AI privacy policy.

This plugin only starts desktop browser runs on your machine. Kane CLI can contact more hosts for mobile devices, remote browsers and HyperExecute, and the plugin uses none of those.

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

In Codex, or the ChatGPT desktop app, install **Kane CLI Agent Tests** from the plugin directory once it is listed, or add this repository as a marketplace:

```
codex plugin marketplace add LambdaTest/kane-cli-plugin
codex plugin add kane-cli-testmu@kane-cli-plugin
```

The skills work on files and run tests on your machine, so in ChatGPT they work only in the desktop app (the listing shows **Desktop only**). Codex has no "Allow cloud runs" setting for plugins, so in Codex the setting reads as off: scaffolding, writing, running your repo's own tests and triage all work, and Kane CLI cloud runs stay off.

## Other Kane plugins

TestMu AI publishes two other things for Kane CLI. This plugin is separate from both.

- The `kane-cli` skill teaches an agent every Kane CLI command. It has no cloud-run switch.
- `kane-qe` shows Kane CLI runs live inside Claude Code. With its "After Claude changes code" setting on `auto`, it asks Claude to run Kane CLI tests on its own. That is kane-qe's setting, and the "Allow cloud runs" switch in this plugin does not control it. Set kane-qe to `offer` or `off` if you want every run to wait for you.

## Support

Plugin issues: https://github.com/LambdaTest/kane-cli-plugin/issues

Kane CLI itself: https://github.com/LambdaTest/kane-cli/issues

## License

Apache-2.0. See `LICENSE`.
