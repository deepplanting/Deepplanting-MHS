# 常见问题

| 现象 | 怎么处理 |
| --- | --- |
| HTTP `401 authentication_required`（MCP 入口） | 未登录时是正常挑战，按 `WWW-Authenticate` 中的 `resource_metadata` 发起 OAuth。授权后仍返回 401 时重新连接并授权。 |
| OAuth 元数据地址未返回 HTTP 200 | 检查服务地址和发现路径，按[兼容记录](compatibility.md#oauth-发现地址)核对标准与兼容路径。 |
| `invalid_redirect_uri` | 记录客户端名称、版本和实际使用的完整 OAuth 回调地址，交给 MHS 管理员核对。QwenWork 使用 `http://localhost:<端口>/callback` 时，生产已支持动态端口，无需逐次登记。 |
| DCR 返回 `invalid_client_metadata` | 核对注册的 `token_endpoint_auth_method` 是否为 `none`。 |
| 授权或令牌端点返回 `invalid_request` | 核对请求参数、回调地址、scope 和 PKCE S256 设置，再按实际出错端点排查。 |
| 令牌端点返回 `invalid_grant` | 重新发起 OAuth，确认客户端沿用同一轮授权的客户端 ID、回调地址和 PKCE verifier。 |
| 工具返回 `invalid_arguments` 或 `unknown_tool` | 前者按工具定义修正参数，后者重新读取当前账号的 `tools/list`。 |
| 工具返回 `control_denied` | 当前账号未获准控制，请核对账号授权与设备权限。 |
| QwenWork 返回 `MCP_CONNECTOR_OPERATION_UNAVAILABLE` | 核对 MCP 地址和 OAuth 选项。未登录的 MCP 请求返回 `401` 并给出资源元数据地址。授权服务器元数据的标准路径和兼容路径见[兼容记录](compatibility.md)。若仍失败，请记录失败阶段。 |
| 已登录，设备列表为空 | 核对登录的是正确的温室平台账号，以及该账号是否绑定设备，或已有设备、单元或项目共享权限。 |
| 已添加 MHS，但连接器或工具没显示 | Agent 应提示用户完全退出并重启客户端。重启后检查连接器及工具列表，再继续授权或调用 `list_devices`。 |
| 已连接 MHS，但当前聊天没显示新工具 | 新开聊天或重新连接 MHS，刷新工具列表。 |
| `device_not_found` 或实时刷新被拒绝 | 从 `list_devices` 复制完整设备 ID，并确认登录账号有访问权限。被共享人可读取已上报记录，主动刷新需要设备所有者账号。 |
| 历史查询返回 `range_limited`，或导出返回 `partial` | 查看响应中的实际开始和结束时间。较早记录的传感器列映射可能无法核实，应将该段标为未覆盖。 |
| CSV 下载链接过期 | 重新调用导出工具生成链接。若仍无法下载，确认发起导出的账号会话和设备访问权限仍有效。 |
| 导出范围太长或行数超限 | 缩短时间范围，分段导出。每次最多 31 天、25,000 行。 |

反馈问题时附错误码、客户端版本和出错步骤。请勿公开验证码、访问令牌、下载链接或传感器数据。

## 迁移与去重

已有条目若指向 [endpoints.json](../endpoints.json) 中的同一 URL，且通过[接入验收](tools.md#接入验收)，可以继续使用原名称。确需改名时，先保留原条目，验证新条目能授权并调用工具后再清理重复项。不同客户端的授权缓存规则可能不同，改名后可能需要重新 OAuth。

[返回接入说明](../README.md)
