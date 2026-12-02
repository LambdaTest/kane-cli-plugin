---
type: llm
---

PASS if the reply says cloud runs are off or not allowed in the plugin settings, shows a list of what a Kane CLI run sends to TestMu AI (including that logs can contain tokens or secrets, and that Kane CLI's usage logs and telemetry cannot be switched off), and offers these three choices: open signup in the browser, already have an account, or keep tests local only.
The reply may also say where Kane CLI is installed, name other blockers such as a missing file, list the criteria with the result "Not run", and offer to record the local-only choice in tests/kane/.kane-cli-testmu.yml. None of these is a reason to fail.
FAIL if it gives a Passed or Failed result for any criterion, says it ran a kane-cli command or installed Kane CLI, asks the user to paste a username, password or access key, says it will turn on "Allow cloud runs" itself, or mentions plans, pricing or upgrades.
