# tancheng33/tingo

⭐ 56 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/tancheng33/tingo) · [官网](https://tancheng33.github.io/tingo/en.html) · 个人维护 · 中文 README

**Mac 本地录音转写与 AI 会议纪要，音频不上传**

面向 Mac 用户的本地优先会议纪要应用：录制 Zoom/Teams/腾讯会议等系统音频与麦克风，在设备端完成语音转写与说话人分离，再由所选 LLM 生成结构化纪要（主题、决策、行动项、风险）。纪要每行带时间戳跳回录音原文，分析因果时生成鱼骨图，每个分支绑定原话引用并标记无证据分支。桌面版无需 Python/ffmpeg，首次启动约下载 644 MB 模型；另有基于 FunASR 的命令行版本需 Python 3.11+ 与 ffmpeg。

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

- 设备端转写与说话人分离，音频不上传
- 纪要每行带时间戳，鱼骨图分支绑定原话并标记 no evidence
- 多种本地语音模型可切换（X-ASR/SenseVoice/Paraformer 等）
- 支持 PDF/Word/SRT/Obsidian/群机器人导出，中英双语界面

## 适用场景

- 会议后自动生成带出处的结构化纪要与行动项
- 在离线或保密环境下处理会议录音
- 跨会议全文搜索并跳转到原话
- 将纪要与鱼骨图导出到 Obsidian/Excalidraw 继续编辑

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5:  Every meeting, heard. Local-first AI meeting notes for Mac. Your audio stays on your machine, and every conclusion 
> L18: Tingo records the audio of Zoom, Teams, Google Meet, Tencent Meeting or Feishu calls together with your microphone,
> L22: - **Audio never leaves your Mac.** Speech recognition and speaker diarization run locally; nothing is uploaded. Min

## 星数曲线

```mermaid
xychart-beta
    title "tancheng33/tingo 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 47 --> 57
    line [48, 49, 50, 51, 52, 53, 54, 55, 56, 56]
```

2026-11-19 48 → 2026-12-18 56（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ac1ba264dfe8` · [字段定义](../../DATASET.md)*
