# Puzzaks/PAIOS

⭐ 178 · Dart · Unlicense · 推送 2026-12-24 · [GitHub](https://github.com/Puzzaks/PAIOS) · [官网](https://puzzak.page) · 个人维护

**安卓端 100% 离线运行 Gemini Nano 的私人 AI 界面**

一款 Flutter 构建的安卓应用，通过 Google AI Core/ML Kit GenAI Prompt API 在设备本地调用 Gemini Nano 进行推理，聊天、附件与提示词均留在手机上。提供多模型通道管理、思考模式、视觉输入、屏幕上下文、数字助理角色、RAG 工具链与远程 MCP 服务器接入；内置 OpenAI 兼容的局域网 HTTP 服务器（端口 11435）与自托管离线 Web UI。限制：设备端推理存在 256-token 输出上限与 25 秒生成窗口，需 Android 14+ 与 8GB+ RAM 等硬件条件。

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

- 100% 设备端离线推理（Gemini Nano/Google AI Core），网络功能默认关闭
- OpenAI 兼容局域网 API 服务器（/v1/chat/completions 等，SSE 流式）与自托管离线 Web UI
- 数字助理角色、视觉输入与屏幕上下文读取
- 远程 MCP 服务器接入与端上子代理流水线，6 种语言界面

## 适用场景

- 在无网络环境下进行私密本地 AI 对话
- 把手机作为局域网内的本地 AI 服务器供其他客户端调用
- 将应用设为系统数字助理并在任意应用上弹出聊天气泡

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3:  A 100% offline, private, and powerful interface for Google's Gemini Nano
> L33: - **100% Offline & Private by design**: Core AI inference runs 100% on-device with Gemini Nano (`Google AI Core`), 
> L50: - **Local AI Server (OpenAI-Compatible LAN API)**:

## 星数曲线

```mermaid
xychart-beta
    title "Puzzaks/PAIOS 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-19", "2026-12-21", "2026-12-25"]
    y-axis "stars" 172 --> 179
    line [173, 174, 175, 176, 177, 178, 178]
```

2026-11-26 173 → 2026-12-25 178（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `154a94afce18` · [字段定义](../../DATASET.md)*
