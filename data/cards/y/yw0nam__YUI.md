# yw0nam/YUI

⭐ 30 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/yw0nam/YUI) · [官网](https://yw0nam.github.io/YUI/) · 个人维护

**把已有 LLM agent 变成桌面 VRM 桌宠伴侣的应用**

YUI 是一款桌面透明叠加层应用，为用户已运行的 agent（OpenClaw、Hermes Agent）或任意 Chat Completions 兼容端点提供 VRM 角色形象：在窗口上行走、跟随光标、以表情/口型/语音呈现 agent 回复，支持主动搭话、最多 4 个角色同台、插件与技能扩展、TTS/STT 语音接线。本体不含模型，需外部 brain；工具调用能力依赖模型质量（README 自述 GPT-OSS-120B/Gemma-4-26B 下部分功能可靠性较低）。支持 macOS（Apple Silicon）与 Windows x64 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VRM 桌宠行为：窗口边缘行走、跳跃、跌落与物理落地
- 接入 OpenClaw/Hermes Agent 或任意 OpenAI 兼容端点作为 brain
- TTS（Irodori/OpenAI/Fish Audio）与 STT（兼容端点/Groq）语音支持
- 插件/技能系统与多角色同屏对话

## 适用场景

- 给已有的 coding agent 配一个桌面形象并语音对话
- 桌面环境里用 VRM 角色接收提醒与主动问候
- 导入自己的 VRM 模型和 Tavern Card 建立角色

## 场景标签

`AI 助手` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L22: YUI connects to two kinds of backend: an agent over the `websocket` protocol (OpenClaw or Hermes Agent), or any ser
> L80: YUI is the body, and the model or agent you connect is the brain. YUI notices what happens, such as a message from 
> L88: YUI supports OpenClaw and Hermes Agent today. Another agent can join by implementing the WebSocket contract (every 

## 星数曲线

```mermaid
xychart-beta
    title "yw0nam/YUI 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-24"]
    y-axis "stars" 21 --> 31
    line [22, 24, 25, 26, 27, 28, 29, 30, 30]
```

2026-11-25 22 → 2026-12-24 30（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `49c3c790990d` · [字段定义](../../DATASET.md)*
