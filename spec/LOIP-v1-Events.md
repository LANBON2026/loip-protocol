# LOIP v1 Events Profile

公开协议版本：`1.0.0`

## 1. 目的

事件通道减少轮询延迟，但不是状态数据库。客户端首次连接、发现 revision 跳跃、解析失败或重新连接后，必须通过 `GET /api/v1/devices` 获取权威快照。

## 2. WebSocket 连接

- URI：`ws://<host>:<port>/api/v1/events` 或 mDNS 声明的 HTTPS 对应 URI。
- 鉴权：HTTP Upgrade 请求中的 `Authorization: Bearer <token>`。
- 服务端必须正确响应 WebSocket PING/PONG。
- 建议客户端心跳30秒，断线后使用带抖动的指数退避重连，最大60秒。

## 3. 通用事件包

```json
{
  "protocol_version": "1.0.0",
  "event_id": "boot7-109",
  "revision": "43",
  "type": "state_changed",
  "device_id": "112233445566",
  "component_id": "switch:1",
  "state": {
    "on": true
  }
}
```

`event_id`、`revision` 和 `type` 必填。事件与单一设备无关时可以省略 `device_id` 和 `component_id`。

设备没有可信时钟时可以省略 `timestamp`；存在时必须使用 RFC 3339 UTC，例如 `2026-08-11T09:30:00Z`。客户端不得依赖设备时间进行事件去重。

## 4. 标准事件类型

| type | 必需字段 | 含义 |
|---|---|---|
| `state_changed` | device_id、component_id、state | 组件状态发生变化；`state` 为该组件完整当前状态 |
| `availability_changed` | device_id、online | 设备在线状态变化 |
| `topology_changed` | 无 | 设备或组件增删/模式变化；客户端必须重新读取快照 |
| `button_pressed` | device_id、component_id、action | 无状态按键事件 |
| `scene_activated` | device_id、component_id | 场景触发事件 |
| `command_result` | request_id、status，可选 error | 异步命令完成或失败 |
| `server_restarting` | 无 | 网关准备重启，客户端应进入重连流程 |

`button_pressed.action` v1 允许 `single`、`double`、`long_press`、`long_release`；设备只能发布实际支持并已声明的动作。

## 5. 顺序与恢复

- 服务端必须在任何可观察变化后递增/更换 `revision`。
- WebSocket 对单连接按发送顺序传递事件，但网络断线可能丢失事件。
- revision 是不透明字符串，客户端不得计算其差值。客户端每次新建/重建 WebSocket 后必须重新读取 `/devices`；连接期间遇到无法解析的事件或 `topology_changed` 时也必须重新读取快照。
- 服务端不得要求客户端通过回放全部历史事件恢复状态。
- 事件中的组件状态必须与同 revision 或之后的 `/devices` 快照语义一致。

## 6. 轮询实现

L8 等不支持 WebSocket 的实现：

- 在 `/info` 声明 `transports.events="polling"`；
- 正确支持 `/devices` 和 `revision`；
- 应该支持 ETag/304 以降低轮询成本；
- 客户端建议30秒轮询，命令后可以立即刷新一次。
