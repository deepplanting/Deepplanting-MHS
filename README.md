# 接入 MHS 温室管理

[English](README.en.md)

[使用示例](examples/prompts.md) · [工具说明](docs/tools.md) · [常见问题](docs/troubleshooting.md) · [兼容记录](docs/compatibility.md)

将 MHS 添加到你的 AI 客户端，用自己的温室平台账号查询有权访问的设备、查看传感器历史和导出 CSV。

## Agent 接入顺序

用户要求接入 MHS 时，读完文档后先按当前客户端的指南自行添加连接器。已有同地址的连接时，优先复用。保存后，若客户端支持，由 Agent 发起 OAuth 并打开登录页，用户在 MHS 登录页完成手机号验证。授权后，由 Agent 调用 `list_devices` 验收。

只有 Agent 无法完成添加时，才说明卡在哪一步，并请用户完成该步骤。若当前客户端没有添加入口或不支持 OAuth，请说明限制。

如果已添加成功但客户端仍未显示 MHS 或其工具，Agent 应提示用户完全退出并重启客户端。重启后刷新工具列表，再继续授权或调用 `list_devices` 验收。

## 选择客户端

| 客户端 | 指南 |
| --- | --- |
| Codex | [接入指南](clients/codex.md) |
| QwenWork（千问办公） | [桌面与网页端说明](clients/qwenwork.md) · [桌面 JSON](clients/qwenwork.json) |
| WorkBuddy | [桌面接入指南](clients/workbuddy.md) · [桌面 JSON](clients/workbuddy.json) |
| 豆包工作 | [桌面接入指南](clients/doubao.md)，端到端待验收 |

## 手动添加

其他客户端需要支持远程 Streamable HTTP 和 OAuth。生产已验证以下 HTTP 回环回调支持动态端口：`localhost:<端口>/callback`、`127.0.0.1:<端口>/callback` 和 `127.0.0.1:<端口>/oauth/callback`。其他回调请确认服务端是否已允许。

机器可读参数以 [endpoints.json](endpoints.json) 为准。千问的 `streamable-http`、WorkBuddy 的 `streamableHttp` 和豆包工作的 `HTTP` 均指 Streamable HTTP。[客户端前置条件](docs/compatibility.md#接入前置条件)

| 选项 | 值 |
| --- | --- |
| 名称 | Deepplanting-MHS |
| 服务地址 | `https://www.deepplanting.com/entrance/mhs/mcp` |
| 传输方式 | Streamable HTTP |
| 认证方式 | OAuth |
| Scope（若客户端要求） | `mhs:read` |

## 登录并验证

打开 MHS 登录页，用自己的温室平台手机号和验证码完成授权。回到客户端后，发送：

> 请调用 MHS 的 `list_devices`，列出我有权限的温室控制器。

按[接入验收](docs/tools.md#接入验收)区分成功、空列表和调用失败。已有同地址的连接时，见[迁移与去重](docs/troubleshooting.md#迁移与去重)。

只在 MHS 登录页填写验证码。公开配置和问题反馈中请勿附带验证码、访问令牌或传感器数据。
