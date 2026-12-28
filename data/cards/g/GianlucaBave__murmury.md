# GianlucaBave/murmury

⭐ 45 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/GianlucaBave/murmury) · [官网](https://murmury.pages.dev) · 个人维护

**通话实时问答的本地 AI 助手：读会议音频，用你的文档作答且不被屏幕共享捕捉**

面向 Mac 与 Windows 的开源通话辅助工具：通过 ScreenCaptureKit 在本机捕获 Zoom/Meet/Teams 通话音频，用 Whisper 本地转写，仅将问题文本与用户文档发送给所选模型，生成带出处（页码/单元格/时间点）的回答并显示在一个屏幕共享无法捕捉的窗口中。支持 Anthropic/OpenAI/Gemini/Grok/Groq/Mistral/OpenRouter 的 API key，也可经 Ollama 或 LM Studio 使用本地模型或公司 OpenAI 兼容服务器。限制：文档之外的问题会明确拒答；macOS 仅支持 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 窗口经 macOS 共享排除（NSWindowSharingNone），0 像素出现在三种屏幕捕获 API 中
- 回答的每条内容标注文档出处，PDF 可跳转至引用页
- Whisper 本地转写，音频不出本机；支持 Ollama/LM Studio 实现完全离线
- 支持公司 OpenAI 兼容服务器与 MDM 托管配置

## 适用场景

- 投资人会议前把商业计划书作为文档，实时获得带出处回答
- 客户演示时依据产品规格文档即时应答
- 合同谈判中让助手对照条款文档给出提示

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L38: **A harness, not another AI.** Murmury is an audio harness for calls: it takes the call's audio, transcribes
> L42: **Your AI, your choice.** Use your own key for Claude, OpenAI, Gemini, Grok (xAI), Groq, Mistral or
> L84: - **Audio never leaves the Mac.** Transcription runs locally; only the text of a question goes to

## 星数曲线

```mermaid
xychart-beta
    title "GianlucaBave/murmury 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 29 --> 46
    line [30, 31, 33, 34, 36, 37, 39, 42, 44, 45, 45]
```

2026-11-29 30 → 2026-12-28 45（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `16b79b125efe` · [字段定义](../../DATASET.md)*
