# 接入 MHS 温室管理

[English](README.en.md)

[使用示例](examples/prompts.md) · [工具说明](docs/tools.md) · [常见问题](docs/troubleshooting.md) · [兼容记录](docs/compatibility.md)

将 MHS 添加到你的 AI 客户端，用自己的温室平台账号查询有权访问的设备、查看传感器历史和导出 CSV。

## 选择客户端

| 客户端 | 指南 |
| --- | --- |
| Codex | [接入指南](clients/codex.md) |
| QwenWork（千问办公） | [接入指南](clients/qwenwork.md) |
| WorkBuddy | [接入指南](clients/workbuddy.md) |
| 豆包工作 | [桌面接入指南](clients/doubao.md)，端到端待验收 |

### QwenWork

桌面端已实测连接和调用工具。公开帮助文档暂未列出网页版自定义 MCP 入口。 [桌面与网页端接入说明](clients/qwenwork.md) · [桌面端 JSON 配置](clients/qwenwork.json)

### 手动添加

支持远程 MCP 的其他客户端可尝试使用以下参数。客户端需要支持 Streamable HTTP 和 OAuth，回调地址也需符合 MHS 的允许规则。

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
