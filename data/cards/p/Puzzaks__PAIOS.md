# Puzzaks/PAIOS

⭐ 178 · Dart · Unlicense · 推送 2026-12-24 · [GitHub](https://github.com/Puzzaks/PAIOS) · [官网](https://puzzak.page) · 个人维护

**安卓端完全离线运行 Gemini Nano 的私人 AI 聊天应用**

面向 Android 终端用户的开源聊天应用，通过 Google AI Core / ML Kit GenAI Prompt API 在设备端调用 Gemini Nano 推理，提示词、聊天与附件不离开手机。功能覆盖多模型通道切换（stable/preview）、思考模式、视觉输入、系统数字助理角色、屏幕上下文、RAG 与工具链、远程 MCP 服务器、OpenAI 兼容的局域网 HTTP API（端口 11435）以及自托管离线 Web UI。限制：依赖较新的旗舰芯片，输出上限 256 token，需 Android 14+ 与 8GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 离线端侧推理，基于 Google AI Core 的 Gemini Nano
- OpenAI 兼容局域网 API（/v1/chat/completions 等，SSE 流式）
- 远程 MCP 服务器接入与端侧子代理管线
- 支持浮动聊天气泡与 Gemini 云端接力提示

## 适用场景

- 在无网络环境下使用手机端 AI 聊天
- 把手机作为局域网内的 OpenAI 兼容推理服务器
- 将应用设为 Android 数字助理并读取屏幕上下文

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3:  A 100% offline, private, and powerful interface for Google's Gemini Nano
> L26: - **100% Offline & Private by design**: Inference runs on-device with Gemini nano (`Google AI Core`). Prompts, chat
> L44:  - On-device HTTP server on port `11435` exposing `/v1/chat/completions`, `/v1/completions`, and `/v1/models` with 

## 星数曲线

```mermaid
xychart-beta
    title "Puzzaks/PAIOS 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 171 --> 179
    line [172, 173, 174, 175, 176, 177, 178, 178]
```

2026-11-25 172 → 2026-12-24 178（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a3b87bd9eb4b` · [字段定义](../../DATASET.md)*
