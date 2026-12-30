# altic-dev/FluidVoice

⭐ 13,897 · Swift · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/altic-dev/FluidVoice) · [官网](https://www.fluidvoice.com) · 组织维护

**macOS 离线听写应用：本地语音转文字与 AI 清理**

面向 macOS 用户的免费开源离线语音输入工具，可在任意 Mac 应用中听写，全部语音识别与文本清理在本地运行，无需云端。内置多款本地 STT 模型（Fluid Speech、Nemotron、Parakeet、Qwen3 ASR、Whisper 等），并可选本地 Fluid 1.1 模型做去填充词、格式化等清理，也可接入自己的云端 AI 提供商。另提供无 bot 的本地会议转录（说话人标注、摘要、导出）、语音控制 Mac 的 Command Mode、以及供编码 agent 读取会议记录的本地 CLI 与 SSE API。仓库本身为 macOS 应用（GPLv3，macOS 15+），iPhone/Windows/Linux 为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 下载:GitHub Release 附件 累计 354,796(60 个 release)

## 能力要点

- 多款本地语音识别模型内置可选（含 Whisper 支持 Intel Mac）
- 本地 Fluid 1.1 模型做文本清理，可选自带 OpenAI/Groq 云端 API
- 无 bot 本地会议转录：实时字幕、说话人标注、摘要与 Markdown/JSON 导出
- 本地 CLI 与 SSE API 供 Claude Code 等编码 agent 读取会议记录

## 适用场景

- 在任意 Mac 应用中用语音输入并自动清理文稿
- 本地录制并转录会议，生成摘要与说话人记录
- 通过语音命令启动应用、运行快捷指令
- 让编码 agent 通过本地 API 读取会议转录内容

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12: **Free, open-source, offline voice-to-text dictation and local meeting transcription for macOS.** Dictate into any 
> L50: - **100% Local Speech-to-Text** — Run Fluid Speech, Nemotron Speech 3.5, Parakeet, Qwen3 ASR, Cohere Transcribe, Ap
> L54: - **Bot-Free Meeting Transcription (FluidMeet)** — Record online or in-person meetings locally with live captions, 

## 星数曲线

```mermaid
xychart-beta
    title "altic-dev/FluidVoice 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 13313 --> 13950
    line [13366, 13389, 13411, 13434, 13452, 13454, 13472, 13480, 13525, 13535, 13547, 13557, 13562, 13577, 13591, 13645, 13671, 13688, 13702, 13717, 13732, 13754, 13769, 13789, 13820, 13840, 13897]
```

2026-12-01 13,366 → 2026-12-30 13,897（+531）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6991c9c2fc14` · [字段定义](../../DATASET.md)*
