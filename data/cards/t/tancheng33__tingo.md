# tancheng33/tingo

⭐ 75 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tancheng33/tingo) · [官网](https://tancheng33.github.io/tingo/en.html) · 个人维护 · 中文 README

**Mac/Windows 本地会议录音转写与 AI 纪要工具，录音不上传**

桌面应用，录制 Zoom、Teams、腾讯会议、飞书等系统音频与麦克风，在本机完成转写与说话人区分；纪要由用户选择的 LLM 生成，含主题、决议、带负责人与期限的行动项及风险。每条结论附时间戳可回放原声，鱼骨图分支绑定原文引用并标记无证据分支。支持中英混合转写、实时滚动纪要、录音中快速笔记、全文检索、说话人纠正与声纹记忆。安装包约 13 MB，无需 Python 或 ffmpeg。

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

- 本地转写与说话人分离，纪要每条带时间戳可回放原声
- 鱼骨图分支绑定引用原文，并标记无证据结论
- 可换语音识别模型：X-ASR、SenseVoice、Paraformer、Fun-ASR-Nano、Parakeet-TDT、Apple Speech
- 导出 PDF/Word/SRT/Obsidian/Markdown，支持飞书、钉钉、企微群机器人

## 适用场景

- 开会时实时生成会议纪要和待办清单
- 把中英混合的会议录音转成带说话人的文字稿
- 不想把录音上传云端，用 Ollama 本地离线生成纪要
- 给会议结论做溯源，查每条决议是谁在原声里说的

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L26: Tingo records the audio of Zoom, Teams, Google Meet, Tencent Meeting or Feishu calls together with your microphone,
> L30: - **Your audio stays on your computer.** Transcription and speaker diarization run locally. A cloud model receives 
> L145: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "tancheng33/tingo 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 49 --> 77
    line [51, 52, 53, 54, 55, 56, 57, 62, 65, 72, 75]
```

2026-12-03 51 → 2027-01-01 75（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f8a322d301d1` · [字段定义](../../DATASET.md)*
