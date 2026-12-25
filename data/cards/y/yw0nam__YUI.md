# yw0nam/YUI

⭐ 30 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/yw0nam/YUI) · [官网](https://yw0nam.github.io/YUI/) · 个人维护

**把你已运行的 AI agent 变成桌面 VRM 形象的伴侣应用**

桌面伴侣应用，为用户已有的 agent（OpenClaw、Hermes Agent）或任意 OpenAI 兼容端点提供 VRM 角色载体：角色在窗口上行走、表情与口型随对话变化、语音 TTS/STT、最多四个角色共享桌面。本体不含模型，记忆、主动发起、后台任务等能力依赖接入的 agent；工具调用脚本编写需要擅长 tool calling 的模型，README 明示部分模型不可靠。提供 macOS/Windows 安装包，仅支持 Apple Silicon 与 Windows x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VRM 角色以透明置顶覆盖层形式在窗口上行走、停留、互动
- 接入 OpenClaw/Hermes Agent 或任意 OpenAI 兼容端点作为大脑
- TTS（Irodori/OpenAI/Fish Audio）与 STT（OpenAI 兼容/Groq）语音链路
- 插件与技能系统扩展工具，无遥测、无自动更新

## 适用场景

- 让已有的 OpenClaw/Hermes Agent 以桌面角色形式与我对话
- 用语音和表情与接入的 LLM 模型互动
- 加载自己的 VRM 模型自定义桌面角色

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: License: PolyForm Noncommercial 1.0.0
> L80: YUI is the body, and the model or agent you connect is the brain. YUI notices what happens, such as a message from 
> L82: YUI ships no model of its own, so pick the brain by what it can do. Her settings, your Threads, terminals and plugi

## 星数曲线

```mermaid
xychart-beta
    title "yw0nam/YUI 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-25"]
    y-axis "stars" 23 --> 31
    line [24, 25, 26, 27, 28, 29, 30, 30]
```

2026-11-26 24 → 2026-12-25 30（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `76bae9468cc9` · [字段定义](../../DATASET.md)*
