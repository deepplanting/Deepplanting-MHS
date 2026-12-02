# 豆包工作桌面接入 MHS

自定义连接器仅在本机生效。市场上架需通过[豆包开放平台](https://open.doubao.com/)，具体入驻资格及验收流程以平台为准。

## 配置

在 Windows 桌面端打开「+ 新建 → 新建自定义连接器」。若没有该入口，当前安装无法按本文自助添加。若客户端仅提供手填 Headers 且无法发起 OAuth，当前客户端无法完成 MHS 授权。

| 字段 | 值 |
| --- | --- |
| 名称 | `Deepplanting-MHS` |
| 传输类型 | `HTTP`（Streamable HTTP） |
| URL | `https://www.deepplanting.com/entrance/mhs/mcp`（末尾无斜杠） |
| Headers | 留空，授权由客户端的 OAuth 流程处理 |

服务参数以 [endpoints.json](../endpoints.json) 为准。表单支持情况以客户端版本为准，JSON 导入待验证。

## 授权与验收

1. 保存并点击「连接」。若客户端提示选择认证方式，选 OAuth。若要求 Scope，填 `mhs:read`。
2. 在浏览器打开的 MHS 登录页输入温室平台手机号和验证码。
3. 回到豆包工作，新开会话并调用 `list_devices`。按[接入验收](../docs/tools.md#接入验收)判断结果。

2026-12-02 的服务端探测验证了 OAuth 发现和两种回环地址的动态注册。豆包桌面端实际回调、令牌交换和工具调用仍待端到端验收。遇到失败时记录客户端版本、失败阶段和错误码。[兼容记录](../docs/compatibility.md) · [常见问题](../docs/troubleshooting.md)
