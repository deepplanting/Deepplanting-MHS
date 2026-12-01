# 在 Codex 中添加 MHS

## 终端

运行：

```bash
codex mcp add Deepplanting-MHS --url https://www.deepplanting.com/entrance/mhs/mcp
```

如果没有自动打开登录页，运行：

```bash
codex mcp login Deepplanting-MHS
```

## 桌面版

打开 Codex 的 MCP 服务器设置，添加名为 `Deepplanting-MHS` 的远程服务器，地址填写 `https://www.deepplanting.com/entrance/mhs/mcp`。传输方式选择 Streamable HTTP，保存后点击「验证身份」。

## 验证

在浏览器打开的 MHS 登录页用自己的温室平台手机号和验证码登录。回到 Codex，请它调用 `list_devices`。Codex 桌面版已通过历史查询和 CSV 导出生产验收。

[返回接入说明](../README.md) · [Codex MCP 官方文档](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)
