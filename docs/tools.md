# MHS 工具和返回数据

| 工具 | 用途 |
| --- | --- |
| `list_devices` | 列出当前账号有权访问的温室控制器。 |
| `list_project_inventory` | 列出可见项目。传入 `project_id` 列出该项目下可见的单元棚。 |
| `describe_device` | 查看指定设备的传感器和通道，获取后续查询用的编号。 |
| `read` | 读取当前可用的设备状态和传感器读数。 |
| `refresh_sensors` | 主动向在线设备请求最近一次本地采样，按账号和设备权限开放。 |
| `get_sensor_history` | 查一个传感器的历史读数，最长 7 天。 |
| `export_sensor_history` | 导出一台设备的一个传感器，最多 31 天、25,000 行。 |
| `get_updates` | 查看 MHS 更新及历史。 |
| `ack_updates` | 用户明确确认后，将已展示的更新标记为已读。 |
| `switch_account` | 退出当前客户端的 MHS 授权，供重新登录。 |
| `control_start` | 用户明确要求且具备权限时，提交输出或模式命令。 |
| `control_status` | 查询现有控制请求的账本状态。 |
| `control_advance` | 推进已提交、需要继续执行的控制请求。 |
| `control_reconcile` | 按设备回报核对现有控制请求的结果。 |

上表列出已记录的公开工具。以当前账号授权后取得的 `tools/list` 为准，客户端缓存可能滞后。项目、历史、导出和刷新工具的可见性取决于服务部署，刷新还受账号策略约束。四个 `control_*` 工具仅对启用控制且获准的账号显示，具体设备操作仍需通过后端权限检查。调用示例见 [Agent 问法](../examples/prompts.md)。

## 接入验收

1. 完成 OAuth 后读取 `tools/list`，确认存在 `list_devices`、`describe_device`、`read`。有专项需求时，对照上表逐项核对所需工具名称。缺少可选工具时先核对部署和账号权限。
2. 调用 `list_devices`。当 `ok: true` 且 `data.devices` 为数组时，设备列表调用成功。每条设备记录可用 `device_id` 继续查询。第一页为空且 `data.next_cursor` 为空，表示当前账号没有可见设备。返回游标时，传入该值继续查询。
3. MCP `isError: true`、MHS `ok: false` 或缺少 `data.devices` 数组均未通过设备列表验收。优先读取 `structuredContent`，客户端仅展示文本时读取其中的 JSON。按[错误码表](troubleshooting.md)定位失败阶段。

### 设备列表返回样例

以下是 MCP 工具结果的脱敏节选。示例省略 `content`，其中的文本块也包含 MHS 结果的 JSON。成功响应可能附带 `update_notice`。用原始协议响应时，在 JSON-RPC 的 `result` 内查看这些字段。

**成功，有可见设备**

```json
{
  "isError": false,
  "structuredContent": {
    "ok": true,
    "data": {
      "devices": [
        { "device_id": "example-device-001", "name": "示例温室设备", "model": "示例型号", "online": true }
      ],
      "total": 1,
      "next_cursor": null
    },
    "simulation": false
  }
}
```

**成功，首页无可见设备**

```json
{
  "isError": false,
  "structuredContent": {
    "ok": true,
    "data": { "devices": [], "total": 0, "next_cursor": null },
    "simulation": false
  }
}
```

**失败，分页参数超出范围（例如 `limit: 30`）**

```json
{
  "isError": true,
  "structuredContent": {
    "ok": false,
    "error": { "code": "invalid_arguments", "message": "limit 必须为 1～20" }
  }
}
```

## 项目与单元棚

温室资源按「项目 → 单元棚 → 设备」组织。设备列表、状态、历史和 CSV 导出均限于当前账号有权访问的设备。

项目和单元棚列表默认每页 20 条。返回 `next_cursor` 时，沿用原参数并传入该值继续查询。

## 输出动作与运行模式

`manual` 对应手动模式，`auto` 对应自动模式，`smart` 对应智能控制模式。向用户展示「支持模式」和「当前模式」时使用中文名称；调用工具时使用原始英文枚举。当前模式为 `null` 时，显示「未知」。

先用当前连接的 `describe_device` 核对通道类型和可用动作。下表列出动作与设备输出码的对应关系。单路工具参数以当前服务返回的 `values` 为准，升级期间客户端可能看到不同版本的参数。

| 通道类型 | 设备输出码 | 动作 | MCP `target` |
| --- | --- | --- | --- |
| 三路（`three_way`） | `1` | 停止 | `"stop"` |
| 三路（`three_way`） | `2` | 打开（正转） | `"open"` |
| 三路（`three_way`） | `3` | 关闭（反转） | `"close"` |
| 单路（`relay`） | `2` | 打开（接通） | 若 `values` 为动作名，使用 `"open"`；若为数字，使用 `100` |
| 单路（`relay`） | `3` | 关闭（断开） | 若 `values` 为动作名，使用 `"close"`；若为数字，使用 `0` |

三路通道的 `applied` 表示对应的输出电脉冲已完成。机械是否到位需由位置或限位反馈确认。

控制请求超时后，用原 `request_id` 查询或对账。当前实现不会因请求超时自动退出智能模式。需要交回手动或自动运行时，由用户明确选择 `manual` 或 `auto`，再通过 `control_start` 提交 `operation: "mode"` 并核对结果。

## 实时传感器刷新

`read` 读取已上报的记录，`refresh_sensors` 向设备请求快照。调用时填写 `list_devices` 返回的完整 `device_id`，设备名称和简称用于查找设备。主动刷新要求账号有设备查看权限并通过现有刷新授权。

上报读数的单位在 `read` 的 `sensors[].unit`，快照单位在 `refresh_sensors` 的 `samples[].unit`。单位取自设备关联的传感器模板。若 `unit` 为 `null` 或旧版本未返回该字段，请标为「单位未知」。

`fresh` 表示收到新快照，`cached` 表示复用既有快照。冷却按设备计 30 秒，窗口内重复调用会复用已有请求或结果。`age_ms` 是设备生成快照时的采样年龄。`pending` 表示仍在等待应答，`offline` 或 `timed_out` 时若有数据库备用读数，应注明来源。

## 历史查询

开始和结束时间请带时区。默认跨度不超过 12 小时时逐条返回已入库的上报记录（`resolution: "raw"`）；超过 12 小时至 7 天时按香港时间整点分组，返回有效样本的算术均值（`resolution: "1h"`、`aggregation: "mean"`）。显式指定 `resolution: "raw"` 可在 7 天内逐条查询。小时结果附最小值、最大值和有效、无效、缺失样本数，没有有效读数时均值为 `null`。

有 `next_cursor` 时可以继续翻页。绘图和统计时使用响应中的 `unit`。若 `range_limited: true`，以响应中的实际时间范围为准。

## CSV 导出

CSV 按时间升序逐条列出入库记录，列为 `recorded_at`、`value`、`quality`、`unit`。同一时间戳的多条记录会保留。时间戳使用 UTC，无效或缺失读数在 `value` 列留空，由 `quality` 区分。

导出响应包括行数、实际查询范围和 10 分钟有效的下载链接。如果早期传感器绑定无法核实，返回 `partial` 并说明原因。请妥善保管下载链接和 CSV。
