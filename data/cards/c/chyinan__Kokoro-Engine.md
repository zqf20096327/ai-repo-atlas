# chyinan/Kokoro-Engine

⭐ 204 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/chyinan/Kokoro-Engine) · 个人维护

**桌面 AI 虚拟角色引擎：形象+语音+长期记忆的本地对话**

基于 Tauri v2（React + Rust + SQLite）的跨平台桌面虚拟角色运行时：支持 Live2D 形象渲染、TTS/STT 语音链路、视觉输入、长期记忆（embedding + FTS5 BM25 + RRF 混合检索）与情感状态，用户可导入 SillyTavern 角色卡、连接本地或云端 LLM 服务。扩展方式为 MOD（HTML/CSS/JS + QuickJS 沙箱）与 MCP Server 接入，另内置 QQ/Telegram/Discord/LINE/Webhook 五种 Bot 服务。发布版提供安装包下载；核心代码 MIT，但依赖的 Live2D Cubism SDK 需遵守其专有许可条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Live2D 渲染 + TTS/STT/视觉输入的多模态对话闭环
- 本地优先记忆层：embedding + BM25 + RRF 混合检索与梦境整理
- MOD 框架与 MCP Server 外部工具调用
- 内置 QQ/Telegram/Discord/LINE/Webhook Bot 服务

## 适用场景

- 在桌面上养一个有长期记忆、能语音对话的 AI 角色
- 导入 SillyTavern 角色卡，多人格分别延续对话
- 通过 Telegram/QQ 等平台远程与角色交互
- 用 MOD 和 MCP 自定义角色能力与界面

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  在桌面上运行有形象、有声音、有长期记忆的 AI 角色。
> L118: - 支持 Ollama 、llama.cpp 与 OpenAI 、Anthropic 兼容协议API接口

## 星数曲线

```mermaid
xychart-beta
    title "chyinan/Kokoro-Engine 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-18"]
    y-axis "stars" 160 --> 208
    line [164, 190, 197, 200, 199, 200, 201, 200, 201, 200, 202, 203, 204, 204]
```

2026-11-19 164 → 2026-12-18 204（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `eb7fde34e9c3` · [字段定义](../../DATASET.md)*
