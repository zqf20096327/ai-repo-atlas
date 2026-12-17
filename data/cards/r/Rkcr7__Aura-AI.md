# Rkcr7/Aura-AI

⭐ 122 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Rkcr7/Aura-AI) · [官网](https://aura-ai-stealth.netlify.app/) · 个人维护

**隐形屏幕悬浮 AI 助手：面试考试实时答题与截图解析**

运行于 Windows（macOS 分支开发中）的桌面隐形悬浮层应用：通过 Deepgram 语音转写实时监听对话，调用 Cerebras/Groq/Gemini 等 LLM 生成回答，支持最多 4 张截图的视觉问答；窗口通过 WDA_EXCLUDEFROMCAPTURE 从屏幕共享/录制中排除，以快捷键控制透明度、模型切换与点击穿透。API key 由用户自备，配置存于 ai_providers.json 与 .env，经 run.bat/pip 安装依赖运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Deepgram 实时语音转写 + LLM 实时生成面试辅导回答
- 截图视觉问答，单次最多 4 张图，支持 Cerebras/Gemini 多模型切换
- WDA_EXCLUDEFROMCAPTURE 使窗口不被屏幕录制与共享捕获
- 多 provider 多 key 管理，带 Test Connection 预检与故障回退

## 适用场景

- 面试或考试时在屏幕悬浮层获取实时问题解答
- 对屏幕上的编程题截图并获取解题步骤
- 配置多个 API key 与模型以在高强度使用下保持响应

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L68: Aura sits on top of your screen as an **invisible overlay** during live interviews and exams. It **listens** to con
> L86: Choose your **Primary AI Model** (default for all responses — Cerebras shown here for maximum speed) and an optiona

## 星数曲线

```mermaid
xychart-beta
    title "Rkcr7/Aura-AI 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 102 --> 126
    line [104, 105, 106, 109, 110, 112, 113, 115, 116, 117, 119, 121, 122, 124, 123, 122, 122]
```

2026-11-18 104 → 2026-12-17 122（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7799ab6c6870` · [字段定义](../../DATASET.md)*
