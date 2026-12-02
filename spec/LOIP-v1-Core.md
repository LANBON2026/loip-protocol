# LOIP v1 Core

公开协议版本：`1.0.0`

## 1. 范围

LOIP Core 定义与传输无关的统一语义。HTTP、WebSocket、MQTT、Home Assistant 和未来适配器必须使用本文件规定的 ID、设备、组件、状态、命令、响应和错误码。

Core 不规定旧 App、旧云 MQTT、Mesh/ESP-NOW 内部帧、驱动结构体或 NVS 布局。

## 2. JSON 基本规则

- 编码必须为 UTF-8。
- 属性名和枚举值必须使用小写英文 `snake_case`。
- 布尔值必须使用 JSON `true`/`false`，不得使用字符串 `"true"`/`"false"`。
- 数字必须使用 JSON number，不得把数值编码为字符串，明确声明为不透明 ID/修订号的字段除外。
- 未知字段必须被客户端忽略，以支持兼容扩展。
- 不适用或不可获得的可选字段应该省略，不应该用 `null`、`-1`、`255` 等哨兵值代替。
- 百分比统一为整数 `0..100`；温度统一为摄氏度，允许小数；时间长度统一为秒。
- 对外字段不得直接泄露 C 枚举、位图、内存布局或 `esp_err_t` 作为唯一语义。

## 3. 标识符

### 3.1 gateway_id 与 device_id

- 当前 L8/L9/L10 必须使用设备 Wi-Fi MAC 的12位小写十六进制文本，例如 `aabbccddeeff`。
- ID 不得包含冒号、连字符或大小写变化。
- Root 变化、设备改名、重启和固件升级不得改变设备 ID。
- Root 自身同时是 gateway 和一个 device，因此其 `gateway_id` 可以等于自身 `device.id`。

### 3.2 component_id

- 格式必须为 `<type>:<positive-index>`，例如 `switch:1`、`cover:2`、`fan:1`。
- 同一设备内必须唯一，并在拓扑不变时跨重启、改名和固件升级保持稳定。
- 索引从1开始；不得把 UI 数组下标直接作为对外 ID。
- 如果设备模式切换导致组件类型真正改变，旧组件消失、新组件出现，并产生 `topology_changed` 事件。

### 3.3 request_id、event_id 与 revision

- `request_id` 由客户端生成，长度1至64个可打印 ASCII 字符，用于关联命令和结果。
- `event_id` 由网关生成，在一次启动周期内唯一。
- `revision` 是不透明字符串。客户端只能比较是否相等，不得假定它是可安全转换的整数。
- 每次对外可观察的拓扑、在线状态或组件状态变化必须生成新的 `revision`。

## 4. 网关信息

网关信息至少包含：

```json
{
  "protocol": "loip",
  "protocol_version": "1.0.0",
  "gateway_id": "aabbccddeeff",
  "manufacturer": "LANBON",
  "series": "L10",
  "model": "L10",
  "firmware_version": "3.0.0",
  "api_enabled": true,
  "transports": {
    "http": true,
    "events": "websocket"
  },
  "limits": {
    "max_command_body_bytes": 1024,
    "max_devices": 64,
    "max_components_per_device": 8,
    "offline_retention_seconds": 249
  }
}
```

规则：

- `protocol` 必须为 `loip`。
- `protocol_version` 必须遵循本规范的版本规则。
- `series` 当前允许 `L8`、`L9`、`L10`，但客户端不得把它作为能力判断依据。
- `transports.events` 为 `websocket` 或 `polling`。实现 WebSocket 的设备仍必须支持 HTTP 快照恢复。
- 固件可以增加 `hardware_version`、`build`、`locale` 等字段。

## 5. 设备快照

完整快照结构：

```json
{
  "protocol_version": "1.0.0",
  "gateway_id": "aabbccddeeff",
  "revision": "42",
  "devices": []
}
```

### 5.1 Device

每个设备至少包含：

```json
{
  "id": "112233445566",
  "name": "Living Room Panel",
  "manufacturer": "LANBON",
  "series": "L10",
  "model": "L10-HS",
  "online": true,
  "role": "child",
  "components": []
}
```

规则：

- `role` 为 `gateway` 或 `child`。
- Root 必须作为 `role=gateway` 的设备出现在 `devices[]` 中。
- 离线子设备必须在实现声明的 `offline_retention_seconds` 内保留并设置 `online=false`；超过该时间或用户明确移除后可以删除，删除必须改变 revision 并产生拓扑变化。
- `model` 是稳定产品型号；固件内部软件类型码可以放入可选的 `diagnostics.legacy_type_code`，客户端不得依赖它。
- `components` 必须是数组。信号中继等无可控功能的设备允许为空数组。

### 5.2 Component

```json
{
  "id": "switch:1",
  "type": "switch",
  "name": "Ceiling Light",
  "enabled": true,
  "features": ["on_off"],
  "commands": ["set_on", "toggle"],
  "state": {
    "on": false
  },
  "constraints": {}
}
```

规则：

- `type` 必须来自组件目录，或使用厂商扩展 `x_<vendor>_<type>`。
- `features` 描述组件支持的标准功能。
- `commands` 是该组件在在线且启用时结构上支持的命令白名单。客户端不得发送未列出的命令；离线或禁用仍按相应错误处理。
- `state` 只包含本类型定义的状态字段或前缀为 `x_` 的扩展字段。
- `constraints` 提供范围、步长、允许值等运行时约束。
- `enabled=false` 表示组件被用户或设备配置禁用；客户端应显示为不可用且不得发送命令。
- 设备 `online=false` 时，组件 state 只能视为最后已知值，客户端必须把全部组件视为不可用。
- 一个物理面板可以包含任意多个不同类型组件，例如 `fan:1` 与 `light:1`。

## 6. 命令

统一命令请求：

```json
{
  "request_id": "01JABC123",
  "device_id": "112233445566",
  "component_id": "switch:1",
  "command": "set_on",
  "params": {
    "on": true
  }
}
```

规则：

- 所有字段均为必填；无参数命令的 `params` 必须为 `{}`。
- `device_id` 和 `component_id` 必须定位到当前快照中的对象。
- `command` 必须出现在组件的 `commands[]` 中。
- 参数必须满足相应组件类型和 `constraints`。
- 服务端不得静默截断非法范围；必须返回 `invalid_params`。唯一例外是组件类型文档明确允许的转换。
- 命令响应不等于状态事实。客户端最终应以新快照或事件中的状态为准。

### 6.1 成功响应

本地确认完成：

```json
{
  "request_id": "01JABC123",
  "ok": true,
  "status": "completed",
  "revision": "43"
}
```

已经发送给 Mesh 子设备但尚未得到最终状态确认：

```json
{
  "request_id": "01JABC123",
  "ok": true,
  "status": "accepted"
}
```

`status` 只能是：

- `completed`：权威驱动已经提交状态，并且服务端可立即从统一状态源读回执行结果；
- `accepted`：命令已进入 Mesh、ESP-NOW 或其它异步执行链路，但最终硬件状态尚未确认，后续以状态事件、快照或 `command_result` 为准。

服务端不得为了返回 `completed` 而预先修改影子缓存。客户端收到 `accepted` 后不得盲目重试 `toggle`、场景等非幂等动作。

### 6.2 失败响应

```json
{
  "request_id": "01JABC123",
  "ok": false,
  "error": {
    "code": "device_offline",
    "message": "Target device is offline",
    "details": {}
  }
}
```

`message` 用于开发者阅读，不得让客户端解析其文本。客户端必须根据 `code` 处理。

对已经成功解析出 `request_id` 的失败请求，服务端必须回显它。对于 `invalid_json`、`payload_too_large` 等在安全解析请求体前失败的请求，失败响应允许省略 `request_id`；成功响应永远必须包含它。

## 7. 标准错误码

| code | 含义 |
|---|---|
| `invalid_json` | JSON 无法解析 |
| `invalid_request` | 缺少字段、字段类型错误或结构非法 |
| `invalid_params` | 命令参数值、范围或组合非法 |
| `unauthorized` | 未提供或 Token 无效 |
| `forbidden` | 已认证但无权执行 |
| `not_found` | 资源不存在 |
| `device_not_found` | 设备 ID 不存在 |
| `component_not_found` | 组件 ID 不存在 |
| `unsupported_command` | 组件不支持该命令 |
| `device_offline` | 目标设备离线 |
| `busy` | 设备正忙，可稍后重试 |
| `timeout` | 等待设备或内部总线超时 |
| `conflict` | 当前状态或模式与命令冲突 |
| `payload_too_large` | 请求超过实现声明的限制 |
| `rate_limited` | 请求频率超过限制 |
| `internal_error` | 未分类的内部错误 |

固件可以在 `error.details.native_code` 中提供内部诊断码，但不得用它替代标准 `code`。

## 8. 核心互操作原则

- API、事件和 MQTT 中同一组件的状态字段必须完全同名同义。
- Home Assistant 映射不得要求固件增加仅供 HA 使用的私有状态字段。
- 固件内部可以按系列使用不同控制函数，但对外必须产生相同命令结果和状态。
- 设备不支持的能力必须省略，不得上报虚假默认值。
- 客户端必须容忍设备列表顺序和组件数组顺序变化，并按 ID 关联对象。
- `toggle` 只有在服务端能相对统一权威状态原子串行执行时才允许出现在 `commands[]`；否则只提供幂等 `set_on`。
- 所有传输和旧业务变化必须汇入同一个 LOIP 状态观察点，由该点统一提升 revision；HTTP、事件与 MQTT 不得维护互相独立的影子状态。
