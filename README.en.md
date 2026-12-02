# Connect to MHS Greenhouse Management

[简体中文](README.md)

[Example prompts](examples/prompts.md) · [Tool reference](docs/tools.md) · [Troubleshooting](docs/troubleshooting.md) · [Client compatibility](docs/compatibility.md)

Connect MHS to your AI client to list greenhouse devices you can access, query sensor history, and export CSV files.

## Choose a client

| Client | Guide |
| --- | --- |
| Codex | [Setup guide](clients/codex.md) |
| QwenWork | [Desktop and web setup](clients/qwenwork.md) · [Desktop JSON](clients/qwenwork.json) |
| WorkBuddy | [Desktop setup guide](clients/workbuddy.md) · [Desktop JSON](clients/workbuddy.json) |
| DouBaoWork | [Desktop setup guide](clients/doubao.md), end-to-end verification pending |

## Manual configuration

Other clients need remote Streamable HTTP and OAuth support. Production accepts dynamic ports for these HTTP loopback callbacks: `localhost:<port>/callback`, `127.0.0.1:<port>/callback`, and `127.0.0.1:<port>/oauth/callback`. Check with the MHS administrator about other callbacks.

Use [endpoints.json](endpoints.json) for machine-readable service settings. QwenWork uses `streamable-http`, WorkBuddy uses `streamableHttp`, and DouBaoWork labels the same transport `HTTP`. [Client prerequisites](docs/compatibility.md#接入前置条件)

| Setting | Value |
| --- | --- |
| Name | Deepplanting-MHS |
| Server URL | `https://www.deepplanting.com/entrance/mhs/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth |
| Scope, if prompted | `mhs:read` |

## Sign in and verify

On the MHS sign-in page, use the phone number linked to your greenhouse platform account and enter the verification code. Then ask your AI client:

> Call the MHS `list_devices` tool and show the greenhouse controllers I can access.

Use the [acceptance checks](docs/tools.md#接入验收) to distinguish success, an empty list, and a tool failure. If the URL is already configured, see [existing connections](docs/troubleshooting.md#迁移与去重).

Enter your verification code only on the MHS sign-in page. Keep verification codes, access tokens, and sensor data out of public configurations and issue reports.
