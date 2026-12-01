# WorkBuddy 桌面接入 MHS

1. 打开 WorkBuddy 的「MCP 服务管理 → 添加 MCP」，进入 JSON 配置编辑器。
2. 若配置为空，粘贴 [WorkBuddy JSON 配置](workbuddy.json)。若已有服务，将其中的 `Deepplanting-MHS` 条目合并进现有 `mcpServers`，保留其他服务。
3. 保存后返回 MCP 列表，启用 `Deepplanting-MHS` 并点击「连接」。在浏览器打开的 MHS 登录页用自己的手机号完成授权。客户端若要求 Scope，填 `mhs:read`。
4. 回到 WorkBuddy，在聊天中请它调用 `list_devices`，列出你有权限的设备。

| 现象 | 检查方式 |
| --- | --- |
| 点击「连接」后浏览器未打开 | 若日志显示 `invalid_redirect_uri`，将回调地址和客户端版本发给 MHS 管理员。公网已验证 `http://127.0.0.1:<动态端口>/oauth/callback` 的动态注册。 |
| 完成网页授权后仍显示「需要认证」 | 若日志显示 `expired-without-refresh`，请管理员确认 WorkBuddy 回环的令牌响应包含 `expires_in`。修复后重新连接并授权。 |

此页适用于桌面自定义 MCP。WorkBuddy 市场连接器使用云端 OAuth，需单独验收。反馈问题时请省略验证码、授权码和令牌。

[返回接入说明](../README.md) · [客户端兼容记录](../docs/compatibility.md)
