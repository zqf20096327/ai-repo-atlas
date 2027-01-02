# tancheng33/tingo

⭐ 75 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/tancheng33/tingo) · [官网](https://tancheng33.github.io/tingo/en.html) · 个人维护 · 中文 README

**开源本地会议纪要应用：录音转写、分说话人、生成结构化纪要**

面向 Mac/Windows 桌面用户的会议记录工具：录制 Zoom/Teams/腾讯会议/飞书等会议音频与本机麦克风，在本地完成转写与说话人分离，再由所选 LLM 生成含议题、决定、待办与风险的结构化纪要。每条结论带时间戳可回听录音，因果分析生成鱼骨图并标注无证据分支。音频不上传，转写本地运行；离线纪要需通过 Ollama 下载本地模型。安装包约 13 MB，运行无需 Python 或 ffmpeg，支持 PDF/Word/SRT/Obsidian/Markdown 导出。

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

- 本地转写与说话人分离，音频保留在本机
- 纪要每条带时间戳，点击回听原始录音；鱼骨图分支绑定原话并标记 no evidence
- 可切换多种本地语音模型（X-ASR、SenseVoice、Paraformer、Parakeet 等）
- 通过 Ollama 使用本地模型离线生成纪要

## 适用场景

- 开会时实时生成纪要、决定与待办清单
- 不出传录音的前提下本地转写会议内容
- 会后检索跨会议的发言原文并回听时间点
- 把纪要导出为 Obsidian 笔记或 SRT 字幕

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L26: Tingo records the audio of Zoom, Teams, Google Meet, Tencent Meeting or Feishu calls together with your microphone,
> L30: - **Your audio stays on your computer.** Transcription and speaker diarization run locally. A cloud model receives 

## 星数曲线

```mermaid
xychart-beta
    title "tancheng33/tingo 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 49 --> 77
    line [51, 52, 53, 54, 55, 56, 57, 62, 65, 72, 75, 75]
```

2026-12-04 51 → 2027-01-02 75（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c2d9f35ee8b4` · [字段定义](../../DATASET.md)*
