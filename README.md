# 接入 MHS 温室管理

[English](README.en.md)

[使用示例](examples/prompts.md) · [工具说明](docs/tools.md) · [常见问题](docs/troubleshooting.md) · [兼容记录](docs/compatibility.md)

将 MHS 添加到你的 AI 客户端，用自己的温室平台账号查询有权访问的设备、查看传感器历史和导出 CSV。

## 选择客户端

| 客户端 | 指南 |
| --- | --- |
| Codex | [接入指南](clients/codex.md) |
| QwenWork（千问办公） | [接入指南](#qwenwork) |
| WorkBuddy | [接入指南](clients/workbuddy.md) |

### QwenWork

1. 打开「扩展 → 连接器 → 添加 → 粘贴 JSON 配置」。
2. 粘贴 [qwenwork.json](clients/qwenwork.json) 的完整内容，点击「导入」。
3. 在 MHS 连接器中发起授权。若客户端要求选择认证方式，选 OAuth；若要求填写 scope，填 `mhs:read`。

MHS 公网已验证 QwenWork 的动态端口注册及登录页。用户已在 QwenWork 桌面连接 MHS 并成功调用工具。JSON 导入是否自动发起 OAuth 待确认。 [QwenWork 官方导入说明](https://help.aliyun.com/zh/qwenwork/qw-connectors-1)

### 手动添加

支持远程 MCP 的其他客户端可尝试使用以下参数。客户端需要支持 Streamable HTTP 和 OAuth，回调地址也需符合 MHS 的允许规则。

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

如果列表为空，检查温室平台上该账号是否已绑定设备，或是否已有设备、单元或项目的共享权限。如果收到 `invalid_redirect_uri`，请把客户端名称、版本和完整回调地址发给 MHS 管理员。

只在 MHS 登录页填写验证码。公开配置和问题反馈中请勿附带验证码、访问令牌或传感器数据。
