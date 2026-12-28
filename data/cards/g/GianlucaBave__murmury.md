# GianlucaBave/murmury

⭐ 45 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/GianlucaBave/murmury) · [官网](https://murmury.pages.dev) · 个人维护

**会议通话实时问答助手：屏幕共享不可见的本地文档检索窗口**

面向 Zoom、Meet、Teams 通话的桌面应用：通过 ScreenCaptureKit 在本机读取通话音频，用 Whisper 本地转写，将问题连同用户文档送入所选模型，在屏幕共享不可见的窗口中流式给出带出处引用（页码、单元格、时间）的回答。支持 Anthropic、OpenAI、Gemini、Grok、Groq、Mistral、OpenRouter 的 API key，或 Ollama/LM Studio 本地模型及 OpenAI 兼容自建服务器。Mac 需 Apple Silicon 与 macOS 13+，Windows 提供 64 位安装包；文档不涵盖的问题明确拒答。限制：音频处理目前基于 macOS API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 窗口经 NSWindowSharingNone 排除于屏幕共享与录屏，提供 0 像素捕获验证脚本
- 本地 Whisper 转写，音频不离机；Ollama/LM Studio 本地模型时数据全部留在本机
- 支持 PDF、Excel、Word、PPT、.ods、.vtt 等多格式文档，逐条回答标注出处并可点击定位
- 支持 MDM 分发的组织级托管配置（macOS 配置描述文件/Windows 注册表/managed.json）

## 适用场景

- 投资者电话或客户演示时实时查询商业计划书、产品规格
- 合同谈判中即时检索条款并核对原文出处
- 本地模型环境下完全不外传数据的通话辅助

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L6:  Live answers with their source during Zoom, Meet and Teams calls, in a window screen sharing doesn't capture.
> L38: **A harness, not another AI.** Murmury is an audio harness for calls: it takes the call's audio, transcribes
> L42: **Your AI, your choice.** Use your own key for Claude, OpenAI, Gemini, Grok (xAI), Groq, Mistral or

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `dbf80d4e5e07` · [字段定义](../../DATASET.md)*
