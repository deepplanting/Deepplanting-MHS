# 客户端兼容记录

| 客户端 | 已验证 | 待验证 |
| --- | --- | --- |
| Codex 桌面版 | 生产 OAuth 登录、设备查询、历史查询、CSV 导出及实时传感器快照。实测先返回 `fresh`，再在冷却内返回 `cached`。 | |
| QwenWork 2.1.0 | 生产端点接受两种动态端口的 `localhost` 回调，授权端点返回登录页。用户已在桌面端连接 MHS 并成功调用工具。 | JSON 导入是否自动发起 OAuth，以及实测调用的具体工具。 |
| QwenWork 网页端 | 公开帮助文档给出了桌面端接入步骤。 | 网页端自定义远程 MCP 入口、OAuth 回调和客户端注册方式待平台确认。 [千问接入指南](../clients/qwenwork.md#网页端) |
| MCP Inspector 1.0.0 | 外部 OAuth 连接、设备列表、设备详情和只读查询。 | |
| WorkBuddy 桌面版 | 公网动态注册、浏览器授权回调和令牌交换。 | 令牌有效期兼容修复部署后，重新授权并调用 `list_devices`。市场版云端 OAuth 另行验证。 |
| 豆包工作 Windows 桌面版 | 2026-12-02 服务端探测通过 OAuth 发现及两种样例回环地址的动态注册。 | 客户端实际回调、令牌交换和工具调用待验证。[豆包工作接入指南](../clients/doubao.md) |

最近一次公网发现路径复核为 2026-12-02。上表中未列日期的条目沿用历史验收记录。生产构建号未核实，各客户端全流程需按表中的待验证项跟进。

## 接入前置条件

| 客户端 | Streamable HTTP 写法 | OAuth 与动态客户端注册（DCR） | 回调地址 | 本地自定义接入 |
| --- | --- | --- | --- | --- |
| Codex 桌面版 | 表单选 Streamable HTTP，CLI 传 `--url` | OAuth 生产已验证 | 由客户端提供，须符合 MHS 允许规则 | 支持 |
| QwenWork 桌面版 | JSON 用 `streamable-http` | 连接与工具调用已有记录，最新配置导入后自动启动 OAuth 待验证 | 已验证 `http://localhost:<端口>/callback` 动态注册 | 支持 |
| QwenWork 网页端 | 待确认 | 待确认 | 待确认 | 公开帮助暂未列出入口 |
| WorkBuddy 桌面版 | JSON 用 `streamableHttp` | DCR、OAuth 回调和换令牌已验证，令牌有效期兼容待复测 | 已验证 `http://127.0.0.1:<端口>/oauth/callback` 动态注册 | 支持 |
| 豆包工作桌面版 | 表单选 `HTTP` | 需客户端支持 OAuth，客户端完整流程待验证 | 实际客户端回调待确认，见下方服务端样例 | 需提供「新建自定义连接器」入口 |
| MCP Inspector 1.0.0 | 选 Streamable HTTP | 外部 OAuth 已验证 | 由客户端提供，须符合 MHS 允许规则 | 支持 |

规范传输名为 Streamable HTTP，机器可读值为 `streamable-http`。各客户端按表中格式配置。[服务参数](../endpoints.json)

## OAuth 发现地址

2026-12-01 公网测试中，以下四条路径及各自带末尾斜杠的形式均返回 HTTP 200。客户端配置仍填写 [MCP 服务地址](https://www.deepplanting.com/entrance/mhs/mcp)。本次修复后的 QwenWork 重新接入仍待验证。

2026-12-02，维护方独立复核了下表四个发现路径及其四个尾斜杠变体，八个地址均返回 HTTP 200。

同日的接入反馈复核了四个无尾斜杠路径，另记录未授权初始化返回 HTTP 401，动态注册端点对 `http://localhost:53001/callback` 和 `http://127.0.0.1:53002/callback` 均返回 HTTP 201。客户端授权、令牌交换和工具调用需分别验收。

| 类型 | 标准路径 | 兼容路径 |
| --- | --- | --- |
| OAuth 授权服务器 | `/.well-known/oauth-authorization-server/entrance/mhs` | `/entrance/mhs/.well-known/oauth-authorization-server` |
| 受保护资源 | `/.well-known/oauth-protected-resource/entrance/mhs/mcp` | `/entrance/mhs/mcp/.well-known/oauth-protected-resource` |
