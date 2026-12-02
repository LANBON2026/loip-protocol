# LOIP v1 Component Catalog

公开协议版本：`1.0.0`

## 1. 通用规则

- 一个物理设备可以包含多个组件，同类型组件用稳定索引区分。
- `features`、`commands` 和 `constraints` 必须反映真实能力，不得为了统一外观虚构不支持的功能。
- 状态中的可选属性不可获得时应省略；值为0、`false` 或 `off` 时不得省略。
- 组件名称是用户可见文本，允许修改；组件 ID 不随名称修改。
- `set_name` 是所有具有本地可修改名称组件的可选通用命令，参数为 `{"name":"..."}`。实现必须声明命令后才能接受，并在 `constraints.name.max_bytes` 中声明固件实际 UTF-8 字节上限。

## 2. switch

适用：一至四路继电器开关、混合面板中的独立开关通道。

```json
{
  "id": "switch:1",
  "type": "switch",
  "name": "Light 1",
  "enabled": true,
  "features": ["on_off"],
  "commands": ["set_on", "toggle", "set_name"],
  "state": {"on": false},
  "constraints": {}
}
```

| 命令 | params | 说明 |
|---|---|---|
| `set_on` | `on` boolean | 设置开关 |
| `toggle` | `{}` | 基于服务端当前权威状态反转 |
| `set_name` | `name` string | 可选，本地面板支持时使用 |

多路开关必须表现为多个组件，不得用 `switches:[...]` 作为标准模型。

## 3. light

适用：调光器、RGB灯带及真正具有灯语义的附加灯。

基础状态：

```json
{
  "on": true,
  "brightness": 75
}
```

可选 RGB 状态：

```json
{
  "on": true,
  "brightness": 75,
  "color": {"r": 255, "g": 80, "b": 0}
}
```

标准 feature：

- `on_off`
- `brightness`
- `rgb`
- `color_temperature`

标准命令：

| 命令 | params | 要求 |
|---|---|---|
| `set_on` | `on` boolean | feature `on_off` |
| `set_brightness` | `brightness` integer 0..100 | feature `brightness` |
| `set_rgb` | `r`,`g`,`b` integer 0..255 | feature `rgb` |
| `set_color_temperature` | `color_temperature_kelvin` integer | feature `color_temperature` |

亮度0必须表示当前输出关闭。设备可在内部保存上次非零亮度，但该内部记忆不得改变对外0..100语义。

## 4. fan

适用：三档风扇及未来可变速风扇。风扇附加负载必须作为独立 `light` 或 `switch` 组件，不得放入 fan 的 `light` 布尔字段；当前 L9/L10 FanEx 的证据表明它是二态 `switch`。

三档风扇：

```json
{
  "id": "fan:1",
  "type": "fan",
  "name": "Ceiling Fan",
  "enabled": true,
  "features": ["on_off", "speed_levels"],
  "commands": ["set_on", "set_speed_level"],
  "state": {"on": true, "speed_level": 2},
  "constraints": {
    "speed_level": {"min": 0, "max": 3, "step": 1}
  }
}
```

规则：

- `speed_level=0` 必须等价于 `on=false`。
- 非零 `speed_level` 必须等价于 `on=true`。
- `set_on {"on":true}` 在当前档位为0时，恢复最后非零档位；没有历史档位时使用1档。
- `set_speed_level` 参数为 `speed_level`，必须满足 constraints。
- 连续调速设备可以声明 `speed_percent` feature 和 `set_speed_percent` 命令，范围0..100；三档设备不应伪装为连续调速。

## 5. cover

适用：单窗帘、双窗帘和混合面板中的窗帘通道。

```json
{
  "id": "cover:1",
  "type": "cover",
  "name": "Curtain",
  "enabled": true,
  "features": ["open_close_stop", "position"],
  "commands": ["open", "close", "stop", "set_position"],
  "state": {
    "position": 60,
    "motion": "stopped"
  },
  "constraints": {
    "position": {"min": 0, "max": 100, "step": 1}
  }
}
```

规则：

- `position=0` 表示完全关闭，`position=100` 表示完全打开。
- `motion` 为 `opening`、`closing`、`stopped` 或 `unknown`。
- 没有位置校准能力的窗帘不得声明 `position` feature，也不得上报虚假 position。
- `open`、`close`、`stop` 的 params 为 `{}`。
- `set_position` 参数为 `position` 0..100。
- 双窗帘必须使用 `cover:1` 和 `cover:2`。

## 6. water_heater

适用：L8/L10 热水器控制模式。当前产品主要是开关和定时档位，不得在没有温度硬件时虚构当前温度。

```json
{
  "id": "water_heater:1",
  "type": "water_heater",
  "name": "Water Heater",
  "enabled": true,
  "features": ["on_off", "timed_modes"],
  "commands": ["set_on", "set_mode"],
  "state": {
    "on": true,
    "mode": "timer_30m",
    "remaining_seconds": 1520
  },
  "constraints": {
    "mode": {"allowed": ["off", "on", "timer_30m", "timer_60m"]}
  }
}
```

命令：

- `set_on {"on":boolean}`；
- `set_mode` 的 `mode` 必须来自该组件 `constraints.mode.allowed`；
- `custom_timer` 是可选模式。只有组件同时声明其 mode 与 `duration_seconds.min/max/step`，并验证剩余时间和重启恢复语义后才能接受；首个 L8/L10 实现不声明。

具有真实测温和目标温度控制的产品可以额外声明 `temperature_control`，并使用 `current_temperature`、`target_temperature`、`set_target_temperature`；所有范围必须在 constraints 中声明。

## 7. climate

适用：恒温器、空调温控面板。

```json
{
  "id": "climate:1",
  "type": "climate",
  "name": "Thermostat",
  "enabled": true,
  "features": ["target_temperature", "hvac_modes", "fan_modes"],
  "commands": ["set_hvac_mode", "set_target_temperature", "set_fan_mode"],
  "state": {
    "hvac_mode": "heat",
    "hvac_action": "heating",
    "current_temperature": 23.5,
    "target_temperature": 25,
    "fan_mode": "auto"
  },
  "constraints": {
            "hvac_mode": {"allowed": ["off", "heat", "cool", "auto"]},
    "fan_mode": {"allowed": ["auto", "low", "medium", "high"]},
            "target_temperature": {"min": 5, "max": 45, "step": 1, "unit": "celsius"}
  }
}
```

规则：

- `hvac_action` 为只读实际动作：`off`、`idle`、`heating`、`cooling` 或 `fan`。
- 可设置的 mode 必须来自 constraints.allowed。
- `current_temperature` 仅在真实传感器数据有效时上报。
- 内部继电器位不得替代 `hvac_action`；确需公开的辅助继电器应作为独立 switch 组件。

## 8. scene

适用：场景键和已配置场景。

```json
{
  "id": "scene:1",
  "type": "scene",
  "name": "Movie Time",
  "enabled": true,
  "features": ["activate"],
  "commands": ["activate"],
  "state": {},
  "constraints": {}
}
```

- `activate` 参数为 `{}`。
- 成功触发产生 `scene_activated` 事件。
- 场景是无持久开关状态的组件，不得上报伪造 `on`。

## 9. button

适用：只上报物理操作、不提供场景执行语义的按键。

- 常规 `commands` 为空数组。
- `features` 可以包含 `single`、`double`、`long_press`、`long_release`。
- 物理操作通过 `button_pressed` 事件上报。

## 10. sensor

适用：温度、湿度、功率、电量、信号质量等只读属性。

```json
{
  "id": "sensor:1",
  "type": "sensor",
  "name": "Temperature",
  "enabled": true,
  "features": ["measurement"],
  "commands": [],
  "state": {
    "value": 23.5,
    "unit": "celsius",
    "device_class": "temperature"
  },
  "constraints": {}
}
```

标准 `device_class` 首版包括 `temperature`、`humidity`、`voltage`、`current`、`power`、`energy`、`signal_strength`。单位由相应类型规定，不得使用本地化文本。

## 11. repeater

信号中继设备通常没有用户控制组件，可以返回空 `components[]`。如果公开信号质量，使用只读 sensor。不得为了让设备出现在平台中创建虚假 switch。

## 12. binary_sensor

适用：烟雾、燃气、PIR、占用、门窗、接近等只读二态检测。

```json
{
  "id": "binary_sensor:1",
  "type": "binary_sensor",
  "name": "Smoke",
  "enabled": true,
  "features": ["measurement"],
  "commands": [],
  "state": {
    "on": false,
    "device_class": "smoke"
  },
  "constraints": {}
}
```

标准 `device_class` 首版包括 `smoke`、`gas`、`motion`、`occupancy`、`opening`、`problem` 和 `safety`。`on=true` 的具体含义必须与 device_class 一致，例如 smoke 表示检测到烟雾。

## 13. alarm_control_panel

适用：多防区报警面板。防区本身必须分别表现为 `binary_sensor:n`，布防主状态使用一个 alarm_control_panel。

状态：

```json
{
  "alarm_state": "armed_away"
}
```

允许状态：`disarmed`、`arming`、`armed_home`、`armed_away`、`pending`、`triggered`、`unknown`。

标准命令：`arm_home`、`arm_away`、`disarm`。如果固件要求 PIN，是否接受远程 PIN 以及尝试次数限制必须在安全扩展中单独批准；不得把固定 PIN 写入 capabilities 或示例。

## 14. siren

适用：报警铃或可独立控制的警号。

- 状态：`on` boolean；可选 `remaining_seconds`。
- 命令：`set_on {"on":boolean}`；可选 `turn_on_for {"duration_seconds":integer}`。
- duration 范围必须在 constraints 中声明。

## 15. remote

适用：红外遥控发射能力。

- `state` 通常为空对象；
- `features` 可以包含 `send_command`；
- `send_command` 参数使用稳定的 `command_id`，并且必须来自 constraints 中公开的允许列表；
- 红外学习、原始脉冲上传和码库管理不属于 Core v1，后续作为配置扩展设计；
- Core API 不得允许任意长度原始波形直接进入驱动。

## 16. 当前产品映射

| 物理模式 | 标准组件 |
|---|---|
| 1/2/3/4 Gang | 1/2/3/4 × switch |
| Dimmer | 1 × light（brightness） |
| RGB Lamp | 1 × light（brightness + rgb） |
| Fan | 1 × fan |
| FanEx | 1 × fan + 1 × switch（当前 L9/L10）；未来硬件按真实能力选择 |
| Curtain | 1 × cover |
| Double Curtain | 2 × cover |
| 1 Curtain + 1 Gang | 1 × cover + 1 × switch |
| 1 Curtain + 2 Gang | 1 × cover + 2 × switch |
| Heater | 1 × water_heater |
| Thermostat | 1 × climate；可选辅助 switch/sensor |
| Scene panel | N × scene/button |
| Signal repeater | 空组件或只读 sensor |
| 5/6 Gang 或扩展开关 | 5/6 × switch |
| 2-channel dimmer | 2 × light（brightness） |
| Socket / Power strip | N × switch；可选 voltage/power/energy sensor |
| Voltage sensor | 1 × sensor（device_class `voltage`） |
| Smoke / Gas / PIR / Proximity | N × binary_sensor |
| Alarm zones + switches | 1 × alarm_control_panel + N × binary_sensor + N × switch |
| Alarm bell | 1 × siren |
| Roller shutter / large curtain | 1 × cover |
| Infrared | 1 × remote；学习功能后续扩展 |


> 此目录为通用协议词汇；当前销售产品的实际能力以 [PRODUCT-PROFILE.md](../docs/PRODUCT-PROFILE.md) 为准。
