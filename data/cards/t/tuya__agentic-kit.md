# tuya/agentic-kit

⭐ 59 · C · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/tuya/agentic-kit) · [官网](https://agentic-kit.tuya.com) · 组织维护 · 中文 README

**IoT 设备端多模态 SDK：接入涂鸦 AI 平台**

面向智能硬件开发者的设备端多模态 SDK，将设备连接到涂鸦 AI 平台，支持语音/文本低延迟对话、图像理解与生成、设备端 MCP。模块包括 tRTC TCP/UDP 客户端（TCP 全开源、UDP 为预编译静态库）、IoT 客户端（设备激活、MQTT、DP 数据点管理、OTA）、BLE 配网（ESP-IDF）及云业务 API 客户端。构建依赖 CMake >= 3.20，捆绑 mbedTLS、cJSON、coreHTTP、coreMQTT 自动编译；含 posix 示例工程。Apache 2.0 许可。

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

- 语音/文本低延迟对话与图像理解、生成
- 设备端 MCP（Model Context Protocol）支持
- DP 数据点管理：schema 校验、本地缓存、批量上报、下行回调、状态持久化
- 平台与芯片无关：macOS、Linux、FreeRTOS (ESP32)、MIPS、ARM

## 适用场景

- 为 ESP32 等嵌入式设备接入涂鸦 AI 平台的语音对话能力
- 在设备侧实现 MCP 工具调用
- 管理设备数据点上报与 OTA 固件升级

## 场景标签

`多模态` `语音 Agent` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L5: Multimodal device-side SDK for connecting smart hardware to the Tuya AI platform. Supports voice chat, image underst
> L11: - Device-side MCP (Model Context Protocol) support

## 星数曲线

```mermaid
xychart-beta
    title "tuya/agentic-kit 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-22", "2026-12-25"]
    y-axis "stars" 55 --> 60
    line [56, 58, 59, 59]
```

2026-11-26 56 → 2026-12-25 59（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ae2749f0740c` · [字段定义](../../DATASET.md)*
