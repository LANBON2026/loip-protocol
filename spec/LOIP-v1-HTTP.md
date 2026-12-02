# LOIP v1 HTTP Profile

公开协议版本：`1.0.0`

## 1. 服务边界

- 本地 API 仅由当前 Mesh Root/网关提供。
- 默认 TCP 端口为 `8765`，实际端口必须通过 mDNS 发布。
- 基础路径为 `/api/v1`。
- 所有响应正文使用 `Content-Type: application/json; charset=utf-8`。
- 除发现外，所有接口必须按照安全规范鉴权。
- 最低实现必须接受不超过1024字节的命令正文；实现可在 `/info` 声明更大限制。

## 2. mDNS 发现

服务类型：`_lanbon._tcp.local.`

允许的 TXT 字段：

| 字段 | 示例 | 说明 |
|---|---|---|
| `id` | `aabbccddeeff` | gateway_id |
| `api` | `1` | API major |
| `path` | `/api/v1` | 基础路径 |
| `series` | `L10` | 产品系列，仅展示 |
| `model` | `L10` | 产品型号，仅展示 |
| `auth` | `bearer` | 鉴权方式 |
| `scheme` | `http` | `http` 或 `https` |

mDNS 中不得包含 Token、密码、证书私钥、用户信息或其他认证材料。

## 3. 鉴权

请求必须使用：

```http
Authorization: Bearer <token>
```

Token 无效或缺失返回 HTTP `401` 和标准 `unauthorized` 错误。WebSocket 升级也必须使用 Header，不得把 Token 放在 URL 查询参数中。

## 4. GET /api/v1/info

返回网关信息，结构由 `info.schema.json` 定义。

成功状态码：`200`。

用途：

- 验证 Token；
- 读取协议版本；
- 读取传输能力；
- 读取实现限制；
- 确认当前设备是否为可用 Root。

## 5. GET /api/v1/devices

返回 Root 与全部已知子设备的完整快照，结构由 `device-list.schema.json` 定义。

服务端必须在响应中发送：

```http
ETag: "<revision>"
```

客户端可以发送：

```http
If-None-Match: "<last-revision>"
```

如果状态、在线情况和拓扑均未变化，服务端应该返回 `304 Not Modified` 且不返回 JSON 正文。资源受限实现如果暂不支持 `If-None-Match`，仍必须返回正确的 `revision`。

成功状态码：`200` 或 `304`。

## 6. POST /api/v1/command

请求结构由 `command.schema.json` 定义，响应结构由 `response.schema.json` 定义。

HTTP 状态码：

| HTTP | 使用场景 |
|---|---|
| `200` | 命令 `completed` |
| `202` | 命令 `accepted`，等待异步结果/状态 |
| `400` | `invalid_json`、`invalid_request`、`invalid_params` |
| `401` | `unauthorized` |
| `403` | `forbidden` |
| `404` | 设备或组件不存在 |
| `409` | `conflict` 或 `busy` |
| `413` | `payload_too_large` |
| `429` | `rate_limited` |
| `500` | `internal_error` |
| `503` | `device_offline` |
| `504` | `timeout` |

服务端在已经安全解析出 `request_id` 时必须回显它；解析前失败的错误允许省略。同一 HTTP 连接不是命令顺序或幂等性的保证；客户端不得在超时后假定命令未执行。

## 7. GET /api/v1/events

可选 WebSocket 升级端点，详细规则见事件规范。

- 支持者必须在 `/info` 返回 `transports.events="websocket"`。
- 不支持者必须返回 `404` 或 `501`，并在 `/info` 返回 `transports.events="polling"`。
- 无论是否支持 WebSocket，`GET /devices` 都是状态恢复的权威接口。

## 8. 不在 v1 Core HTTP 中的接口

以下功能暂不作为 v1 必选接口：

- 固件升级；
- Wi-Fi 配网；
- 云账户；
- 背景图片上传；
- 完整定时器和自动化编辑；
- 生产测试；
- 恢复出厂；
- Mesh 配对管理。

这些功能可以在后续规范中作为扩展资源增加，但不得塞入标准组件状态或复用已有命令名改变语义。
