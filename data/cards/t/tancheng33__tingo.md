# tancheng33/tingo

⭐ 65 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/tancheng33/tingo) · [官网](https://tancheng33.github.io/tingo/en.html) · 个人维护 · 中文 README

**本地优先的会议录音转写与 AI 纪要应用（Win/Mac）**

桌面应用，录制 Zoom/Teams/Google Meet/腾讯会议/飞书通话与麦克风音频，在本地完成转写与说话人区分；再用用户选择的 LLM 生成结构化纪要（主题、决策、带负责人与期限的行动项、风险），每条结论带时间戳可回听原声，因果分析生成绑定原文引用的鱼骨图并标记无证据分支。支持中英混写转写（X-ASR 默认，可换 SenseVoice 等本地模型）、实时纪要草稿、全量搜索、语音记忆与说话人更正，导出 PDF/Word/SRT/Obsidian/Markdown。安装包约 13 MB，语音模型首次启动单独下载；离线纪要需配 Ollama 本地模型。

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

- 本地转写与说话人分离，录音不上传；配 Ollama 可离线生成纪要
- 纪要每条带时间戳可回听，鱼骨图分支绑定原文引用并标记无证据
- 可换装的本地语音识别模型（X-ASR/SenseVoice/Paraformer/Parakeet 等）
- 导出 PDF、Word、SRT、Obsidian 及飞书/钉钉/企业微信群机器人分享

## 适用场景

- 会议结束后快速生成带出处的纪要和待办清单
- 不想把会议录音上传云端时在本地完成转写与总结
- 中英混合会议或日韩粤语的转写整理
- 复盘会议因果讨论，核对每个结论的原始发言依据

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L23: Tingo records the audio of Zoom, Teams, Google Meet, Tencent Meeting or Feishu calls together with your microphone,
> L27: - **Your audio stays on your computer.** Transcription and speaker diarization run locally. A cloud model receives 
> L33: Looking for a **free, open-source, local alternative to Otter.ai, Granola, Fireflies.ai or Fathom**, an AI meeting 

## 星数曲线

```mermaid
xychart-beta
    title "tancheng33/tingo 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 49 --> 66
    line [50, 51, 52, 53, 54, 55, 56, 57, 62, 65, 65]
```

2026-11-28 50 → 2026-12-27 65（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `df343356d71c` · [字段定义](../../DATASET.md)*
