# tuya/agentic-kit

⭐ 59 · C · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/tuya/agentic-kit) · [官网](https://agentic-kit.tuya.com) · 组织维护 · 中文 README

**将智能硬件接入涂鸦 AI 平台的设备端多模态 SDK**

涂鸦推出的设备端多模态 SDK，用于将智能硬件连接到涂鸦 AI 平台，支持语音/文本对话、图像理解与生成以及设备端 MCP。模块包含 tRTC TCP/UDP 客户端、IoT 客户端（设备激活、MQTT、DP 数据点管理、OTA 升级）、BLE 配网与业务客户端（AI 角色查询与音色查询）。平台与芯片无关，覆盖 macOS、Linux、FreeRTOS（ESP32）、MIPS、ARM；tRTC TCP 部分完全开源，UDP 部分为预编译静态库。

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

- 支持语音/文本低延迟对话与图像理解、生成
- 设备端 MCP（Model Context Protocol）支持
- DP 数据点管理：schema 校验、本地缓存、批量上报、下行回调、状态持久化
- 平台与芯片无关：macOS/Linux/FreeRTOS(ESP32)/MIPS/ARM

## 适用场景

- 为 ESP32 等嵌入式设备接入涂鸦 AI 平台的语音对话能力
- 开发支持 BLE 配网与绑定的 AI 耳机等智能硬件
- 在设备端管理数据点上报与 OTA 固件升级

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: Multimodal device-side SDK for connecting smart hardware to the Tuya AI platform. Supports voice chat, image underst
> L14: - Platform and chip agnostic: macOS, Linux, FreeRTOS (ESP32), MIPS, ARM

## 星数曲线

```mermaid
xychart-beta
    title "tuya/agentic-kit 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-22", "2027-01-01"]
    y-axis "stars" 55 --> 60
    line [56, 58, 59, 59]
```

2026-12-03 56 → 2027-01-01 59（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e096bbb397ec` · [字段定义](../../DATASET.md)*
