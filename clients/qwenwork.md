# 千问办公接入 Deepplanting-MHS

## 桌面端

千问办公 2.1.0 已实测连接 MHS 并调用工具。公网已验证动态端口回调注册。导入 JSON 是否自动弹出 OAuth 授权，以及最近一次 OAuth 兼容更新后的完整流程，仍待复测。

1. 打开「扩展 → 连接器 → 添加 → 粘贴 JSON 配置」，导入 [qwenwork.json](qwenwork.json)。
2. 在「已安装 → 自定义」中启用 `Deepplanting-MHS` 并发起授权。若要求选择认证方式，选 OAuth；若要求填写 Scope，填 `mhs:read`。
3. 在浏览器打开的 MHS 登录页完成手机号验证，回到千问办公新建对话，发送「请调用 `list_devices`，列出我有权限的温室控制器」。

手动添加时选择 Streamable HTTP，名称填 `Deepplanting-MHS`，服务地址为 [https://www.deepplanting.com/entrance/mhs/mcp](https://www.deepplanting.com/entrance/mhs/mcp)。 [千问办公连接器文档](https://help.aliyun.com/zh/qwenwork/qw-connectors-1)

## 网页端

截至 2026-12-02，千问办公公开帮助文档只列出桌面端添加第三方远程 MCP 的步骤，尚未找到网页版的自定义接入入口。网页端的 OAuth 回调地址和客户端注册方式待平台确认。

目前可在桌面端通过 `export_sensor_history` 导出 CSV，再上传到网页版做趋势分析或绘图。 [千问办公常见问题](https://help.aliyun.com/zh/qwenwork/product-faq) · [CSV 导出说明](../docs/tools.md#csv-导出)

[返回接入说明](../README.md) · [兼容记录](../docs/compatibility.md)
