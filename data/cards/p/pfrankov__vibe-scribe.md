# pfrankov/vibe-scribe

⭐ 30 · Swift · MIT · 推送 2026-12-14 · [GitHub](https://github.com/pfrankov/vibe-scribe) · 个人维护

**macOS 会议录音转写与 AI 摘要应用，支持本地运行**

面向 macOS 的会议转写与摘要工具：可从任意应用（Zoom、Meet、Teams、Discord、Slack 等）录制会议，转写后用配置的摘要模型生成同语言摘要；也支持拖放导入已有音视频文件进行转写和摘要。转写可完全本地运行（默认 FluidAudio 提供商，首次使用下载模型），或连接 WhisperServer、OpenAI Whisper API；摘要走 OpenAI 兼容端点，可配置 Ollama 本地或远程服务。需要 macOS 26 及以上，GitHub Releases 提供下载，也可用 Xcode 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从任意应用录制会议并生成同语言 AI 摘要
- 本地转写默认提供商无需 Whisper 服务器或 API key
- 摘要与自动标题走 OpenAI 兼容端点，可配置 Ollama 或 OpenRouter 等服务
- 拖放导入已有音视频文件转写与摘要

## 适用场景

- 记录 Zoom/Teams 等会议并自动生成摘要笔记
- 把已有面试或访谈录音转写并总结
- 在本地 Ollama 模型下处理会议内容而不发送到远程服务

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L6: VibeScribe is a macOS app that records your meetings from any app and turns them into smart summaries using AI.
> L7: Transcription can run on your Mac. For a fully local workflow, also configure a local summary server; selecting a re
> L56: The **Default (FluidAudio)** provider runs transcription on your Mac and downloads its models on first use. It need

## 星数曲线

```mermaid
xychart-beta
    title "pfrankov/vibe-scribe 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-24 30 → 2026-12-23 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8f70d5f4518d` · [字段定义](../../DATASET.md)*
