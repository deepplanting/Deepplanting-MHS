# 客户端兼容记录

| 客户端 | 已验证 | 待验证 |
| --- | --- | --- |
| Codex 桌面版 | 生产 OAuth 登录、设备查询、历史查询、CSV 导出及实时传感器快照。实测先返回 `fresh`，再在冷却内返回 `cached`。 | |
| QwenWork 2.1.0 | 生产端点接受两种动态端口的 `localhost` 回调，授权端点返回登录页。用户已在桌面端连接 MHS 并成功调用工具。 | JSON 导入是否自动发起 OAuth，以及实测调用的具体工具。 |
| MCP Inspector 1.0.0 | 外部 OAuth 连接、设备列表、设备详情和只读查询。 | |
| WorkBuddy 桌面版 | 公网动态注册、浏览器授权回调和令牌交换。 | 令牌有效期兼容修复部署后，重新授权并调用 `list_devices`。市场版云端 OAuth 另行验证。 |

其他客户端需要支持远程 Streamable HTTP 和 OAuth，并使用符合 MHS 规则的回调地址。[手动接入说明](../README.md#手动添加)

## OAuth 发现地址

2026-12-01 公网测试中，以下四条路径及各自带末尾斜杠的形式均返回 HTTP 200。客户端配置仍填写 [MCP 服务地址](https://www.deepplanting.com/entrance/mhs/mcp)。本次修复后的 QwenWork 重新接入仍待验证。

| 类型 | 标准路径 | 兼容路径 |
| --- | --- | --- |
| OAuth 授权服务器 | `/.well-known/oauth-authorization-server/entrance/mhs` | `/entrance/mhs/.well-known/oauth-authorization-server` |
| 受保护资源 | `/.well-known/oauth-protected-resource/entrance/mhs/mcp` | `/entrance/mhs/mcp/.well-known/oauth-protected-resource` |
