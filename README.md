# LANBON LOIP and MQTT — public developer package

Documentation package **1.0.1** (Core/MQTT protocol 1.0.0). This repository distributes protocol documentation, JSON schemas, request examples and Home Assistant MQTT configuration examples. It contains no device firmware, private source history, broker credentials or access tokens.

- [Supported sales models, factory software and capability mapping](docs/PRODUCT-PROFILE.md)
- [Home Assistant direct integration and MQTT setup](docs/QUICKSTART.md)
- Protocol references: [Core](spec/LOIP-v1-Core.md), [HTTP](spec/LOIP-v1-HTTP.md), [Events](spec/LOIP-v1-Events.md), [MQTT](spec/LOIP-v1-MQTT.md), [Security](spec/LOIP-v1-Security.md), [Versioning](spec/LOIP-v1-Versioning.md)
- [Component vocabulary](device-types/Component-Catalog.md) (generic, capability-dependent)
- [Schemas](schemas/) and [examples](examples/); `examples/manifest.json` maps JSON examples to their schemas.
- [Release ZIP and SHA-256](https://github.com/LANBON2026/loip-protocol/releases/tag/v1.0.1)

The reference vocabulary is broader than any individual product. **Use PRODUCT-PROFILE.md for current product support**; never infer support from a schema enum alone. The detailed protocol references are in Chinese; English installation and product mapping are provided above. Customer website guides are separately maintained in English, Chinese, Spanish and Arabic.

## Choose the correct resource

| Resource | Purpose | Install/download |
| --- | --- | --- |
| LANBON HA integration | Installed inside Home Assistant; direct local LOIP connection without MQTT | [HA 0.4.0](https://github.com/LANBON2026/homeassistant-lanbon/releases/tag/v0.4.0) |
| aiolanbon Python library | For developers; automatically installed by the HA integration | [PyPI 0.2.1](https://pypi.org/project/aiolanbon/0.2.1/), `python -m pip install aiolanbon==0.2.1` (Python >=3.11) |
| This protocol package | Documents, schemas and examples; not an HA plugin or firmware | This repository/release |
| Device firmware | Factory-installed compatible products | No panel firmware download or legacy-device upgrade service is provided |

## Developer connection check

Enable Open Integration on the panel. Obtain the current root's address, port and token. Set shell variables locally without sharing their values, then request:

```sh
curl --fail --show-error -H "Authorization: Bearer $LOIP_TOKEN" "http://$LOIP_HOST:8765/api/v1/info"
curl --fail --show-error -H "Authorization: Bearer $LOIP_TOKEN" "http://$LOIP_HOST:8765/api/v1/devices"
```

Use the actual advertised scheme and port. `/devices` is authoritative for component IDs, allowed commands and constraints. To send the switch example, edit its sample IDs first, then POST it to `/api/v1/command` with the same authorization and JSON content type. Observe the result and read state back; for Mesh use the root endpoint and the intended child's `device_id`.

MQTT topics are `loip/GATEWAY_ID/d/DEVICE_ID/c/COMPONENT_ID/{state,command,result}`. Commands use the complete Core JSON envelope; no bare ON/OFF commands and no retained commands. Availability is the literal string `online`/`offline`.

## 中文说明

本包为 LOIP／MQTT 正式公开协议资料，包含协议、JSON Schema、请求示例及 HA MQTT 手动配置示例，不是 HA 插件或面板固件。仅公开支持 LANBON 版；出厂最低软件版本为 L8 4.0.0、L9 2.0.0、L10 3.0.0。既有设备暂不提供开放集成固件升级。型号和功能以产品实施配置为准，协议通用类型目录不等于全部产品能力。热水器 HB/HBU 当前通过 switch 实体控制通断，不承诺温度或恒温实体。
