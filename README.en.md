# Connect to MHS Greenhouse Management

[简体中文](README.md)

[Example prompts](examples/prompts.md) · [Tool reference](docs/tools.md) · [Troubleshooting](docs/troubleshooting.md) · [Client compatibility](docs/compatibility.md) (in Chinese)

Connect MHS to your AI client to list greenhouse devices you can access, query sensor history, and export CSV files.

## Codex

Run this command in your terminal:

```bash
codex mcp add Deepplanting-MHS --url https://www.deepplanting.com/entrance/mhs/mcp
```

If the sign-in page does not open automatically, run:

```bash
codex mcp login Deepplanting-MHS
```

In Codex Desktop, you can also add the server URL in MCP settings, select **Streamable HTTP**, and authenticate. Sensor history and CSV export have been verified in production with Codex Desktop. [Codex MCP documentation](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)

## QwenWork

Desktop connectivity and tool calls have been verified. QwenWork's public help does not document a custom remote MCP setup for the web app. [Desktop setup and web status](clients/qwenwork.md)

Go to **Extensions → Connectors → Add → Paste JSON configuration** and import [qwenwork.json](clients/qwenwork.json).

```json
{
  "mcpServers": {
    "Deepplanting-MHS": {
      "type": "streamable-http",
      "url": "https://www.deepplanting.com/entrance/mhs/mcp"
    }
  }
}
```

Start authorization from the MHS connector. If prompted, select **OAuth** and enter `mhs:read` as the scope. Production tests confirmed OAuth client registration on different local ports and access to the sign-in page. A user confirmed that QwenWork desktop connected to MHS and successfully called tools. Whether JSON import starts OAuth automatically remains unverified. [QwenWork connector documentation](https://help.aliyun.com/zh/qwenwork/qw-connectors-1)

## WorkBuddy desktop

Open MCP Service Management, add the [WorkBuddy JSON configuration](clients/workbuddy.json), then enable `Deepplanting-MHS` and select **Connect**. Complete OAuth in the browser and call `list_devices`. Merge the `Deepplanting-MHS` entry into `mcpServers` if you already have other connections. [WorkBuddy setup and troubleshooting](clients/workbuddy.md)

## Manual configuration

For DouBaoWork on Windows, see the [desktop setup guide](clients/doubao.md) (in Chinese). OAuth discovery and sample loopback registrations were verified on the server. End-to-end client setup is pending.

For another client that supports remote MCP, use these settings. The client's OAuth redirect URI must match a rule supported by MHS.

Use [endpoints.json](endpoints.json) as the canonical source for service settings. QwenWork uses `streamable-http`, WorkBuddy uses `streamableHttp`, and DouBaoWork labels the same transport `HTTP`. [Client prerequisites](docs/compatibility.md#接入前置条件)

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

If the list is empty, check that you signed in to the intended greenhouse platform account and have access to the devices. Use `list_project_inventory` to list accessible projects and pass a `project_id` to list accessible greenhouse units. If you receive `invalid_redirect_uri`, send the MHS administrator your client name, version, and complete redirect URI.

Use the [acceptance checks](docs/tools.md#接入验收) to distinguish an empty result from a tool failure. See [existing connections](docs/troubleshooting.md#迁移与去重) if the URL is already configured.

Enter your verification code only on the MHS sign-in page. Keep verification codes, access tokens, and exported sensor data out of public configurations and issue reports.
