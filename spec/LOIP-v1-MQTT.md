# LOIP v1 MQTT Profile

状态：`profile_version=1.0.0` 冻结（映射已冻结 Core 1.0.0；不改变 HTTP 语义）  
适用：L8 / L9 / L10 及后续系列的**开放 MQTT**。三系列不得另创 topic、字段或开关语义。

本 Profile 只规定传输。payload 复用 Core 的 `device_id`、`component_id`、`state`、`command`、`params`、`error`、`revision`。不得引入系列私有公共字段，不得把旧云 MQTT 或研发期 HA MQTT 当作开放 MQTT。

JSON 中 `protocol_version` 仍为 `1.0.0`。本文件版本为 `profile_version`。

## 1. 范围与隔离

开放 MQTT 是用户自备 broker 上的本地/局域网集成通道。

- 开放 MQTT 与旧 App 云消息及 Mesh 内部通信隔离。此公开产品范围仅为 LANBON 版。
- 固件必须调用与 HTTP/事件相同的 LOIP 能力层；禁止为 MQTT 另写一套 handler 或影子状态。
- 不得内置 LANBON broker 地址、共享证书、私钥、固定用户名/密码或固定 Token。
- broker 主机、端口、用户名/密码、是否 TLS **全部由用户在设备面板配置**。HTTP v1 没有配置接口，不得为此改 HTTP。
- MQTT 3.1.1。`client_id` 必须为 `loip-{gateway_id}`。clean session = true。Keepalive 建议 60 秒。
- 基线允许无 TLS 的局域网 broker，产品必须提示风险；实现有能力时应支持 TLS。不得自动做公网映射。

## 2. 一总一子（唯一开关模型）

只有两个开关。LANBON HA 插件直连和 HTTP API **没有**独立开关。

| 开关 | 默认 | 谁操作 | 作用 |
|---|---|---|---|
| 总开关「开放集成」 | 关 | 设备本地物理操作 | 总闸：关则 HTTP、事件、HA 插件直连、开放 MQTT 全部停止 |
| 子开关「开放 MQTT」 | 关 | 设备本地操作 | 仅在总开关已开时允许连接用户 broker |

另有 MQTT 作用域内选项「HA MQTT Discovery」，**默认关**，不是第三总开关，也不是 HA 集成开关。

存储规则：

- 普通重启：总开关、子开关、Discovery 选项、broker 配置均持久化。
- 用户关掉总开关：运行态立即断开 MQTT 并停止 HTTP/事件；**不擦**子开关、Discovery 选项和 broker 配置。
- 再次打开总开关：恢复 HTTP/事件；若子开关仍为开且配置有效则重连 MQTT；Discovery 随已存选项。
- 配置无效：子开关可以为开，但 **不得连接**；HTTP 不受影响。
- 恢复出厂：总开关关、子开关关、Discovery 关；撤销全部开放 Token；清除 broker 凭据；清理已 retain 的开放 MQTT 消息（见 §8）。

运行态（派生，不得另存影子）：

```text
http_running      = master
mqtt_connected    = master AND mqtt_sub AND config_valid
discovery_active  = mqtt_connected AND discovery
```

公开产品支持范围见 [产品实施配置](../docs/PRODUCT-PROFILE.md)；通用协议目录不等于每个产品都实现全部组件。

## 3. Topic 层级

`{gateway_id}`、`{device_id}` 为 12 位小写十六进制 MAC。`{component_id}` 为 Core ID，**保留冒号**，例如 `switch:1`。

```text
loip/{gateway_id}/availability
loip/{gateway_id}/revision
loip/{gateway_id}/d/{device_id}/availability
loip/{gateway_id}/d/{device_id}/c/{component_id}/state
loip/{gateway_id}/d/{device_id}/c/{component_id}/command
loip/{gateway_id}/d/{device_id}/c/{component_id}/result
```

Root 同时是 gateway 和 device 时，其 `{device_id}` 等于 `{gateway_id}`。

ACL：设备只允许在 `loip/{gateway_id}/#` 发布/订阅。Discovery 开启时额外允许向自己的 `homeassistant/{platform}/{unique_id}/config` 发布（含空 payload 清理）。禁止订阅或发布其它网关命名空间。

## 4. QoS、retain、LWT

全部业务消息 QoS = 1。禁止 QoS 2。

| Topic | 方向 | retain | payload |
|---|---|---|---|
| `.../command` | 设备订阅 | 命令 topic 不得 retain | Core `command.schema.json` |
| `.../result` | 设备发布 | 禁止 | Core `response.schema.json` |
| `.../state` | 设备发布 | 是 | `mqtt-state.schema.json` |
| `loip/{gateway_id}/availability` | 设备发布 + LWT | 是 | 字面量 `online` 或 `offline` |
| `.../d/{device_id}/availability` | 设备发布 | 是 | 字面量 `online` 或 `offline` |
| `loip/{gateway_id}/revision` | 设备发布 | 是 | 当前 opaque `revision` 字符串 |
| `homeassistant/.../config` | 设备发布 | 开启时 retain；关闭时发空 payload 且 retain | 见 §8 |

LWT 必须设在连接前：topic = `loip/{gateway_id}/availability`，payload = `offline`，QoS 1，retain true。  
连上后立即发布同一 topic 的 `online`（retain true），再发布当前 revision 与各组件 state。

availability 使用字面量字符串，这是传输层约定，不改变 Core JSON 里的布尔 `online`。

## 5. Payload 规则

- **command**：必须是完整 Core 命令对象。`additionalProperties` 为 false，禁止外包一层 Profile 字段。缺少 `request_id` → `invalid_request`。禁止接受 HA 默认的裸 `ON`/`OFF` 作为命令方言。
- **result**：完整 Core 响应。错误码只用 Core 表；MQTT 没有 HTTP 状态码。已解析出 `request_id` 时必须回显。
- **state**：信封如下，其中 `state` 必须是该组件的完整当前状态，字段名与 HTTP/事件相同。

```json
{
  "protocol_version": "1.0.0",
  "profile_version": "1.0.0",
  "revision": "106",
  "device_id": "aabbccddeeff",
  "component_id": "switch:2",
  "state": {"on": true}
}
```

- 未知信封字段客户端必须忽略。
- 不适用的可选字段省略，不用 `null`/`-1`。
- 禁止 `kind`、`sw_type`、`status_raw` 及任何系列私有公共字段。需要扩展时使用 Core 的 `x_` 规则。

## 6. revision、幂等、乱序、重连

- `revision` 是不透明字符串，只比较是否相等。每次对外可观察变化由统一 LOIP 观察点提升；MQTT 不得单独维护影子 revision。
- 同一 `component_id` 上，相同 `request_id` 在至少最近 32 条的窗口内重放：返回缓存 result，**不得重执行**（尤其 `toggle`）。
- 乱序：按到达顺序执行；不做重排序缓冲区。幂等 `set_*` 以最后一次为准。
- `accepted` 后客户端不得盲重试非幂等命令；最终以新 state/`command_result` 为准。
- 断线重连：带抖动的指数退避，上限 60 秒（与 Events Profile 一致）。重连成功后：发布 `online`、当前 revision、全部保留组件 state；若拓扑已变，先按 §8 清理失效 Discovery，再按当前快照发布。
- 网关 LWT/`offline` 表示网关不可达。子设备离线只改该 `device_id` 的 availability 与快照 `online=false`，不把网关标为 offline。

## 7. 错误映射

命令结果一律走 Core `error.code`。常见对应：

| 情况 | code |
|---|---|
| 非 JSON / 裸 ON/OFF | `invalid_json` 或 `invalid_request` |
| 缺字段、类型错误 | `invalid_request` |
| 参数越界 | `invalid_params` |
| 未知设备/组件 | `device_not_found` / `component_not_found` |
| 未声明命令 | `unsupported_command` |
| 子设备离线 | `device_offline` |
| 过频 | `rate_limited` |
| 过长 | `payload_too_large` |

配置无效不是一条 MQTT 错误码：表现为不得连接。不要为此新增 Core 错误码。

## 8. Home Assistant MQTT Discovery

默认关闭。仅当 `discovery_active` 为真时发布 config。

- `unique_id` = `loip-{device_id}-{component_id}`，其中 `component_id` 的 `:` 换成 `-`。例如 `loip-aabbccddeeff-switch-2`。重启、重连、改名不得改变。
- config topic = `homeassistant/{platform}/{unique_id}/config`。
- `{platform}` 必须是组件 `type` 在 HA MQTT 中的同名平台（`switch`/`light`/`fan`/`cover`/`water_heater`/`climate`/`scene`/`button`/`sensor`/`binary_sensor`）。`repeater` 以及未经安全批准的 `alarm_control_panel`/`siren`/`remote` **不得**发 Discovery。不得把未知类型映射成 `switch`。
- Discovery 发布给 HA MQTT Switch 的 config **只使用 HA 实际字段**。禁止另发明开/关专用模板字段，禁止未定义模板变量。
  - `qos` 必须为 `1`。`retain` 必须为 `false`（命令发布 retain，不是 config topic retain）。
  - `payload_on`/`payload_off` 为字符串 `ON`/`OFF`。这是 HA 内部 `value`，**不是** `command_topic` 载荷。
  - 唯一可执行命令模板是 HA 的 `command_template`。可用变量/函数以 HA MQTT Switch 为准：`value`、`now()`、`range`、`random` 过滤器。每次渲染必须自己生成新的 Core `request_id`（例如 `now().strftime` 加 `range|random`），测试器不得注入 request_id。`range()` 项数不得超过 HA 继承的 Jinja 沙箱 `MAX_RANGE`（100000）；示例用 `range(100000,199999)`。不得覆盖 `safe_range` 绕开该限制。
  - `command_template` 渲染结果必须是合法 JSON：布尔写成 `true`/`false`，不得把 Jinja `True`/`False` 写进 JSON。`value==payload_on` 时 `command=set_on` 且 `params.on=true`；`value==payload_off` 时 `params.on=false`。通过 `command.schema.json`。
  - 不得把裸 `ON`/`OFF` 当作 `command_topic` 载荷。
  - `value_template` 从 §5 信封读 `value_json.state.on`，输出字符串 `ON` 或 `OFF`，与 `state_on`/`state_off`（字符串，HA `cv.string`）一致。
- `state_topic` 使用 §5 信封；HA 用 `value_template` 映射到 `ON`/`OFF`，不得把整包信封当命令。
- `availability_topic` 对网关实体用 `loip/{gateway_id}/availability`；对子设备实体用该设备 availability。
- 同一 `unique_id` 只对应一个 config topic。重连只覆盖同一 topic，不得生成第二个实体。
- 关闭 Discovery、关闭 MQTT 子开关、关闭总开关或恢复出厂时：对每个已发布 config topic 发送 **空 payload、retain true**，以删除 HA 实体。
- LANBON HA 插件直连（HTTP）与 MQTT Discovery 不要用于同一 HA 实例中的同一设备。固件无法检测，靠默认关闭与清理规则防重复。两种集成的 `unique_id` 不得互相覆盖。

## 9. 版本兼容

- 本 Profile 只映射 Core 1.0.0。不得借 `profile_version` 改变公共语义。
- 客户端忽略未知字段。破坏性变更走 Core v2 / 新 Profile major。
- 不得修改已冻结 HTTP 路径、鉴权、必填 `/info` 字段。MQTT 运行态不通过 HTTP 开关表达。

## 10. 产品实施配置

当前产品的自动发现类型、手动配置和热水器映射见 [PRODUCT-PROFILE.md](../docs/PRODUCT-PROFILE.md)。第 8 节列出协议可表达的平台，不表示各系列均已发布全部平台。
