# altic-dev/FluidVoice

⭐ 13,840 · Swift · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/altic-dev/FluidVoice) · [官网](https://www.fluidvoice.com) · 组织维护

**macOS 离线语音输入应用：本地转写+AI 润色**

macOS 语音转文字应用（GPLv3，macOS 15+），在任何 App 中按全局热键进行语音输入，全程离线运行：内置 Fluid Speech、Parakeet、Qwen3 ASR、Whisper 等本地语音模型负责识别，Fluid 1.1 本地模型可选执行去除填充词、列表格式化、按 App 应用写作风格的文本清理；另提供免机器人的本地会议转写（说话人标注、摘要、导出）与 fluidvoice CLI 供编码代理读取会议记录。可选接入 OpenAI/Groq 等云端 API。Intel Mac 仅支持 Whisper 与 Apple Speech。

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

- 100% 本地语音转文字，支持 Fluid Speech/Parakeet/Qwen3 ASR/Whisper 等 8 类模型
- 本地 Fluid Intelligence 模型做文本清理，无需 API key
- FluidMeet 本地会议转写：说话人标注、摘要、Markdown/JSON 导出
- 语音命令模式控制 Mac，及供 Claude Code 等读取的本地 CLI/API

## 适用场景

- 在任何 Mac 应用中用语音输入并自动润色文字
- 离线录制并转写会议，生成带说话人的摘要
- 为编码代理提供本地会议记录查询接口

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12: **Free, open-source, offline voice-to-text dictation and local meeting transcription for macOS.** Dictate into any 
> L50: - **100% Local Speech-to-Text** — Run Fluid Speech, Nemotron Speech 3.5, Parakeet, Qwen3 ASR, Cohere Transcribe, Ap

## 星数曲线

```mermaid
xychart-beta
    title "altic-dev/FluidVoice 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 13319 --> 13887
    line [13366, 13389, 13411, 13434, 13452, 13454, 13472, 13480, 13525, 13535, 13547, 13557, 13562, 13577, 13591, 13645, 13671, 13688, 13702, 13717, 13732, 13754, 13769, 13789, 13820, 13840, 13840]
```

2026-11-30 13,366 → 2026-12-29 13,840（+474）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `082ac60a5176` · [字段定义](../../DATASET.md)*
