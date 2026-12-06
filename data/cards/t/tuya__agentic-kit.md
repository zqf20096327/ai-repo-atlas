# tuya/agentic-kit

⭐ 56 · C · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/tuya/agentic-kit) · [官网](https://agentic-kit.tuya.com) · 组织维护 · 中文 README

**IoT 设备接入涂鸦 AI 平台的多模态端侧 SDK**

面向嵌入式开发者的 C SDK，将智能硬件接入 Tuya AI 平台，提供语音/文本对话、图片理解与生成、设备侧 MCP 支持。模块划分包括自研 tRTC 协议的 TCP/UDP 客户端、IoT 客户端（设备激活、MQTT、数据点管理、OTA 协议）、业务客户端（AI 角色管理、音色查询）与 BLE 配网；芯片与操作系统无关，覆盖 macOS、Linux、FreeRTOS/ESP32、MIPS、ARM。需 CMake 从源码编译，mbedTLS 等依赖随仓库捆绑编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音/文本对话与图片理解/生成的多模态端侧能力
- 设备侧 MCP（Model Context Protocol）支持
- 数据点（DP）管理：schema 校验、缓存、批量上报、持久化
- tRTC TCP 实现开源，UDP 实现以预编译静态库提供

## 适用场景

- 给 ESP32 等嵌入式设备加入语音对话功能
- 设备端接入 MCP 并管理数据点与 OTA 升级
- 全球化部署的 IoT 产品多数据中心接入

## 场景标签

 · 领域:物联网/AI 硬件

## 证据(README 行号)

> L5: 智能硬件接入 Tuya AI 平台的多模态端侧 SDK，支持语音对话、图片理解/生成、设备侧 MCP。
> L14: - 芯片和操作系统无关：macOS、Linux、FreeRTOS (ESP32)、MIPS、ARM

## 星数曲线

```mermaid
xychart-beta
    title "tuya/agentic-kit 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-18", "2026-12-06"]
    y-axis "stars" 52 --> 57
    line [53, 55, 56, 56]
```

2026-11-06 53 → 2026-12-06 56（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8820ae185aa9` · [字段定义](../../DATASET.md)*
