# emqx/esp32-mcp-mqtt-tutorial

⭐ 26 · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/emqx/esp32-mcp-mqtt-tutorial) · 组织维护 · 中文 README

**教开发者用 ESP32 与 MCP over MQTT 构建 AI 智能设备的教程示例库**

EMQX 博客系列《ESP32 + MCP over MQTT：从 0 到 1 构建情感陪伴 Agent》的示例代码仓库，覆盖 6 个部分：硬件能力封装、大模型控制智能硬件、语音交互、个性化情感 Agent、图像采集与多模态理解。架构分三层：ESP32 运行 MCP Server 封装麦克风/扬声器/摄像头等外设能力，MQTT Broker（EMQX）做服务发现与接入控制，应用层调用 ASR/TTS/LLM/VLM 服务。各部分示例连接公共 broker.emqx.io，需配置用户名使 ESP32 与 MCP 客户端互通。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 部分博客系列配套示例代码（能力封装/语音/图像/情感 Agent）
- ESP32 端运行 MCP Server Tools 封装硬件能力
- MQTT 作为 MCP 传输层，EMQX Broker 提供服务发现与访问控制
- 接入 ASR/TTS/LLM/VLM 实现感知、对话与多模态识别

## 适用场景

- 跟着博客系列从零搭建会听会说会看的情感陪伴设备
- 用大模型通过 MCP over MQTT 控制 ESP32 智能硬件
- 给智能玩具加上语音交互与个性化情感/记忆

## 场景标签

`教程课程` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L4: This is the sample code repository for the blog series "ESP32 + MCP over MQTT: Building Emotional Companion Agents f
> L22:  - ESP32: Runs MCP Server Tools developed based on ESP32 MCP over MQTT, encapsulating hardware capabilities
> L28:  - ASR (Automatic Speech Recognition), TTS (Text-to-Speech), large model inference, multimodal large model photo re

## 星数曲线

```mermaid
xychart-beta
    title "emqx/esp32-mcp-mqtt-tutorial 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-31 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3f0d304956a7` · [字段定义](../../DATASET.md)*
