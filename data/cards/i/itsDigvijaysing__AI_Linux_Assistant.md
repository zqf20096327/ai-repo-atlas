# itsDigvijaysing/AI_Linux_Assistant

⭐ 22 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/itsDigvijaysing/AI_Linux_Assistant) · 个人维护

**Ubuntu GNOME 全本地语音助手：语音控制桌面任务**

面向 Ubuntu GNOME (Wayland) 的本地语音助手应用：语音识别、语言模型与语音合成全部在本机运行，无账号、API key 或云端依赖。功能包括打开应用/文件、调节音量/亮度、网页搜索、读屏回答、唤醒词监听、知识记忆与可搜索历史。采用规则优先匹配简单命令，其余交给模型；电池/充电双档案在 Intel GPU 小模型与 NVIDIA 大模型间路由；危险命令经安全门拦截或确认。GTK4 原生应用，通过 Ollama 运行大模型。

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

- 语音识别、语言模型、语音合成全部本地运行，无云端依赖
- 电池/充电双档案：小模型路由命令，大模型处理聊天与视觉
- 规则优先匹配简单命令，所有变更动作经统一安全门
- 内置桌面工具并支持接入任意 MCP server

## 适用场景

- 不用键盘，语音让电脑打开应用、调音量、搜索网页
- 问屏幕上正在显示什么内容并得到口头回答
- 笔记本离电时用小模型省电完成日常指令

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Phoenix is a local voice assistant for Ubuntu GNOME (Wayland). You talk to it, it talks back, and it does simple des
> L5: Everything runs on your own computer: speech recognition, the language models and the voice. No account, no API key,
> L47: |Big model: chat, tools, vision|Qwen3.5 4B (Ollama `qwen3.5:4b`)|NVIDIA|Gemma 4 E4B|

## 星数曲线

```mermaid
xychart-beta
    title "itsDigvijaysing/AI_Linux_Assistant 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-20", "2026-12-21"]
    y-axis "stars" 14 --> 23
    line [15, 18, 19, 20, 21, 22, 22]
```

2026-11-30 15 → 2026-12-21 22（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `2c53f2c6ca19` · [字段定义](../../DATASET.md)*
