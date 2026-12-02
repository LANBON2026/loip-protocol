# LOIP v1 Security

公开协议版本：`1.0.0`

## 1. 威胁边界

LOIP v1 是局域网本地控制协议。仅使用明文 HTTP 时，协议不能抵抗同一网络中的被动窃听或主动中间人攻击。产品文档必须明确这一边界，不得把 Bearer Token 描述为端到端加密。

## 2. 默认状态与用户授权

- 新设备和升级后的存量设备应该默认关闭开放集成。
- 用户必须通过面板上的物理操作开启开放集成。
- 面板必须提供查看、重新生成和撤销 Token 的入口。
- 恢复出厂必须撤销所有开放 Token。
- 禁用开放集成后，HTTP/事件服务必须停止或拒绝所有业务请求。

## 3. Token

- Token 必须至少包含128 bit 密码学随机熵。
- 建议编码为32位小写十六进制或等强度的 URL-safe Base64。
- Token 必须持久化在设备安全可用的 NVS 中，不得使用所有设备共享的固定 Token。
- Token 不得出现在 mDNS TXT、普通运行日志、错误响应、源码、示例、崩溃转储或 URL 查询字符串中。
- 用户可以在设备屏幕上读取或扫描 Token；显示过程应该需要物理确认并在超时后隐藏。
- 重新生成 Token 后旧 Token 必须立即失效。

## 4. 传输安全

- 基线实现允许局域网 HTTP + Bearer，前提是用户显式启用并获得明确安全提示。
- 能力允许时应该提供 HTTPS，并在 mDNS 中声明 `scheme=https`。
- 不得自动把开放 API 暴露到公网、UPnP 端口映射或云端反向代理。
- 所有 WebSocket 认证必须通过 Authorization Header，不得使用 URL Token。

## 5. 请求防护

- 服务端必须在解析前检查 Content-Length 和实际接收长度。
- JSON 字符串必须有明确长度上限并保证 NUL 终止后才交给 C 字符串函数。
- 所有设备 ID、组件 ID、命令名和参数必须白名单校验。
- 不得对外直接执行任意内部 handler 名称、函数名或脚本。
- 应限制连续认证失败和命令速率；被限流时返回 `rate_limited`。
- 日志可以记录 request_id、错误码和设备 ID，但不得记录 Authorization Header 或完整敏感正文。

## 6. 发布凭据要求

发布包、Git 仓库、固件源码和文档中不得包含：

- MQTT 客户端私钥或共享设备证书；
- PyPI、GitHub、云服务 Token；
- 恢复码；
- 真实 Wi-Fi、服务器账号密码；
- 可用于生产环境的测试凭据。

发现凭据进入源码或历史记录时，必须先在服务端撤销/轮换，再删除文件。仅删除本地文件不能视为完成处理。

## 7. 开放 MQTT 的安全基线

唯一细则见 `spec/LOIP-v1-MQTT.md`。本条只冻结安全边界：

- 开放集成是默认关闭的总开关；开放 MQTT 是其下默认关闭的子开关。HA/API 没有独立开关。
- Home Assistant MQTT Discovery 默认关闭。
- broker 地址和凭据由用户配置；不得内置 LANBON broker、共享私钥、固定账号或固定 Token。
- 支持用户名/密码，应该支持 TLS；每台网关 `client_id=loip-{gateway_id}`。
- topic 必须限制在该网关 `loip/{gateway_id}/#` 命名空间。
- 命令 topic 不得 retain；状态和 availability 按 MQTT Profile retain。
- 关掉总开关则停止 HTTP/事件并断开 MQTT；普通重启保持开关与配置；恢复出厂关闭两开关、撤销 Token 并清除 broker 凭据与 retain。
