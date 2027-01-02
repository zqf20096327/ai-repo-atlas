# micooz/ossia

⭐ 61 · Rust · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/micooz/ossia) · [官网](https://ossia.apporz.com) · 个人维护 · 中文 README

**AI 乐谱编辑器：用 agent 创建编配乐谱、转录音频与 PDF**

开源（GPL-3.0）乐谱编辑软件，支持 macOS 与 Windows。核心工作流是通过 MCP 连接用户已有的 AI agent，以对话方式创建、编配、分析乐谱；本体内置乐谱库管理、记谱、播放练习（循环、变速、节拍器）、批注与绘制。提供本地 OMR 模型（Audiveris/copista/homr）识别印刷谱与 PDF 图片，实验性音频转录模型将录音转 MIDI 再转乐谱，并导出 MusicXML、MIDI、PDF、PNG、SVG、WAV。本地存储乐谱数据，模型服务为可选下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一键检测并连接多种 AI agent，其他 agent 可经 MCP 配置手动接入
- 本地运行的乐谱识别与音频转录模型服务（可选启用）
- 导入 MusicXML/MIDI/PDF/图片，导出 MusicXML/MIDI/PDF/PNG/SVG/WAV
- 循环播放、变速、节拍器等乐谱练习功能

## 适用场景

- 让 agent 帮我创建或改编一首钢琴谱
- 把 PDF 或图片乐谱导入并校对成可编辑乐谱
- 把录音转成草稿乐谱再修整节奏与版面
- 循环播放片段配合节拍器练习曲目

## 场景标签

 · 领域:音乐/桌面工具

## 证据(README 行号)

> L11: Ossia is open-source AI music notation software. Create, arrange, and practice music with the AI agent you already 
> L24: - Import MusicXML, MIDI, PDF, and score images, with optional local OMR for transcription.
> L25: - Turn any recording into a draft score with an audio transcription model enabled.

## 星数曲线

```mermaid
xychart-beta
    title "micooz/ossia 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 21 --> 63
    line [24, 26, 29, 30, 32, 33, 34, 36, 38, 40, 42, 44, 45, 47, 48, 51, 53, 57, 58, 59, 60, 60]
```

2026-12-04 24 → 2027-01-02 60（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `12a744b99932` · [字段定义](../../DATASET.md)*
