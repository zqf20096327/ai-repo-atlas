# nazarli-shabnam/Cue

⭐ 3 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/nazarli-shabnam/Cue) · 个人维护

**Windows 桌面 AI 助手：隐形 HUD 实时转写答疑 + 点击式视觉教程引导**

基于 Tauri v2 + Rust、React 前端与 Python sidecar 的 Windows 桌面应用。两大模式：Stealth copilot 提供对录屏工具不可见、不抢焦点的 HUD，做本地语音实时转写（Moonshine 小模型）并让所配置的 LLM 对最近转写内容作答；Visual tutor 在任意应用上绘制目标圆环，用户点对位置才进入下一步。面向需要在操作其他应用的同时获得即时问答与步骤引导的 Windows 用户。需 Windows 10 2004+/11、Rust、Node 22+、pnpm、WebView2；处于早期阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对屏幕共享工具不可见且不抢焦点的 HUD，实时转写与流式回答
- 语音识别在本机运行（Moonshine 英文流式小模型，约 45 MB），音频不出本机
- 点击式视觉教程：JSON 定义步骤，监听真实点击与快捷键后推进
- 内置 Gemini/OpenAI/OpenRouter/Groq/Ollama 及任意 OpenAI 兼容服务，密钥存于 Windows Credential Manager

## 适用场景

- 会议或通话时对 Remote 语音内容即时提问
- 为软件操作生成/运行点击引导式新手教程
- 通过 Ollama 在本地无 API key 使用问答功能

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: Windows desktop AI assistant (Tauri v2 + Rust, React, Python sidecar):
> L67: **Choosing the AI:** open **Settings** (the sliders icon; it opens by itself on first run), pick a provider and pas

## 星数曲线

```mermaid
xychart-beta
    title "nazarli-shabnam/Cue 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `0678cfb8da97` · [字段定义](../../DATASET.md)*
