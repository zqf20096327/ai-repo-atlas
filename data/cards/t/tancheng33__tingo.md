# tancheng33/tingo

⭐ 53 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/tancheng33/tingo) · [官网](https://tancheng33.github.io/tingo/en.html) · 个人维护 · 中文 README

**Mac 本地优先会议纪要应用：录音离线转写并生成可溯源纪要**

面向 Mac 用户的本地优先会议纪要工具：录制 Zoom/Teams/腾讯会议等系统音频与麦克风，在设备上完成语音识别与说话人分离，再由用户配置的 LLM 生成含主题、决议、行动项的结构化纪要。每行纪要带时间戳可跳转原声，因果分析渲染为绑定原文引用的鱼骨图并标记无依据分支。桌面版为 Tauri+Rust 的 DMG 安装包，另提供基于 Python 的命令行版本；语音模型一次性下载后可完全离线使用。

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

- 端上转写与说话人分离，录音不上传；纪要可由本地 Ollama 全离线生成
- 纪要每行绑定时间戳可回听，鱼骨图分支标记 no evidence
- 四种本地可切换识别模型：SenseVoice、Paraformer-large、Fun-ASR-Nano、Apple Speech
- 支持 PDF/Word/SRT/Obsidian/群机器人/Markdown 导出与全文检索

## 适用场景

- 不希望会议录音上传云端的本地会议记录
- 中文会议纪要需要准确的标点、数字与人名
- 核验纪要结论在录音中是否有原文依据
- 将会议纪要归档到 Obsidian 或分享到群聊

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5:  Every meeting, heard. Local-first AI meeting notes for Mac. Your audio stays on your machine, and every conclusion 
> L15: Tingo records the audio of Zoom, Teams, Google Meet, Tencent Meeting or Feishu calls together with your microphone,
> L17: - **Audio never leaves your Mac.** Speech recognition and speaker diarization run locally; nothing is uploaded. Min

## 星数曲线

```mermaid
xychart-beta
    title "tancheng33/tingo 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-07", "2026-12-08"]
    y-axis "stars" 42 --> 53
    line [43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 52]
```

2026-11-08 43 → 2026-12-08 52（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e985593de0bb` · [字段定义](../../DATASET.md)*
