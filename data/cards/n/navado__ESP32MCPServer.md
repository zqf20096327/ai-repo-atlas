# navado/ESP32MCPServer

⭐ 68 · C++ · MIT · 推送 2026-11-14 · [GitHub](https://github.com/navado/ESP32MCPServer) · 个人维护

**让 AI 助手经 MCP 读取 ESP32 传感器与总线数据的固件服务**

运行在 ESP32（及仅传感器模式下的 nRF52840）上的 Model Context Protocol 服务器固件，通过 WebSocket / Streamable HTTP 上的 JSON-RPC 2.0 向 AI 客户端暴露 I2C 传感器（BME280 等 7 种）、NMEA 0183 解析、NMEA 2000/OBD-II CAN 帧解码、总线历史查询、BLE 扫描与 GATT 读取。支持多块开发板、mDNS/UDP 发现、WiFi AP 配网、可选 token 认证与 TLS，默认面向可信局域网，认证默认关闭。用 PlatformIO 构建烧录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP over WebSocket/HTTP，支持资源发现、订阅与 4 并发客户端
- I2C 传感器自动扫描 + 7 款驱动，NMEA 0183 多语句解析带校验和
- NMEA 2000 PGN 与 OBD-II 60+ PID 解码，总线历史环形缓冲可经 MCP 查询
- BLE central 扫描与 GATT 客户端（ESP32-S3），mDNS/UDP 设备发现

## 适用场景

- 让 Claude 等 MCP 客户端直接读取船用/车载传感器数据
- 把 I2C 传感器接入 AI 自动化工具链
- 用 AI agent 查询和回放 CAN/NMEA 总线历史
- 通过自然语言助手控制 BLE 设备连接与数据采集

## 场景标签

 · 领域:嵌入式/IoT 基础设施

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) server running on ESP32 (and Nordic nRF52840 in sensor-only mode), exposing real-worl
> L7: Connect an AI agent directly to your hardware: query I2C sensors, parse NMEA 0183 GPS/marine data, decode NMEA 2000 

## 星数曲线

```mermaid
xychart-beta
    title "navado/ESP32MCPServer 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-26", "2026-11-30", "2026-12-01"]
    y-axis "stars" 63 --> 69
    line [65, 66, 64, 65, 66, 67, 68, 68]
```

2026-10-29 65 → 2026-12-01 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `51e1e6c81145` · [字段定义](../../DATASET.md)*
