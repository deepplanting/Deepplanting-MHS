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

For another client that supports remote MCP, use these settings. The client's OAuth redirect URI must match a rule supported by MHS.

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

If the list is empty, check that your account owns a device or has shared access to a device, greenhouse unit, or project. If you receive `invalid_redirect_uri`, send the MHS administrator your client name, version, and complete redirect URI.

Enter your verification code only on the MHS sign-in page. Keep verification codes, access tokens, and exported sensor data out of public configurations and issue reports.
