# GianlucaBave/murmury

⭐ 33 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/GianlucaBave/murmury) · [官网](https://murmury.pages.dev) · 个人维护

**Mac 视频通话中从自有文档实时生成答案的桌面助手**

面向 Zoom、Meet、Teams 通话场景的 macOS 桌面应用：通过 ScreenCaptureKit 在系统内部读取通话音频，本地 Whisper 转录，将问题文本连同用户文档交给所选模型，在屏幕共享不可捕获的悬浮窗口中输出带来源引用的答案。支持 PDF/Excel/Word/PowerPoint 等文档格式，可接入 Claude、OpenAI、Gemini、Grok、Groq、Mistral、OpenRouter 的 API key，或通过 Ollama/LM Studio 使用本地模型。提供 dmg 安装包与源码运行两种方式，未公证（需手动放行），限 Apple Silicon 与 macOS 13+。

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

- 窗口经 NSWindowSharingNone 排除于 ScreenCaptureKit/screencapture/CGWindowListCreateImage 捕获之外
- 本地 Whisper 转录，无会议 bot 加入，转录与答案仅在内存中、退出即消失
- 每条答案标注来源（页码、表格、单元格），文档未涵盖时明确说明而非编造
- Anthropic 走专属 SDK 支持 prompt 缓存与通话前预备答案

## 适用场景

- 投资人通话前携带商业计划书，被问到时实时取用其中数据
- 客户演示中对照产品规格文档即时回答提问
- 谈判场景中检索合同条款原文及页码

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5:  Live answers from your own documents during Zoom, Meet and Teams calls,
> L33: Speech is transcribed on your Mac with Whisper. No bot joins the call and nothing is saved. With Ollama or LM Studi
> L35: **Your AI, your choice.** Use your own key for Claude, OpenAI, Gemini, Grok (xAI), Groq, Mistral or

## 星数曲线

```mermaid
xychart-beta
    title "GianlucaBave/murmury 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-08"]
    y-axis "stars" 8 --> 35
    line [10, 15, 17, 18, 20, 24, 25, 27, 29, 30, 31, 33, 33]
```

2026-11-08 10 → 2026-12-08 33（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `48aa10fff28e` · [字段定义](../../DATASET.md)*
