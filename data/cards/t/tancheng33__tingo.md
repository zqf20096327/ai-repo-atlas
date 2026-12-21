# tancheng33/tingo

⭐ 57 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/tancheng33/tingo) · [官网](https://tancheng33.github.io/tingo/en.html) · 个人维护 · 中文 README

**给开会的人：本地录音转文字并生成带时间戳溯源的会议纪要**

面向 Windows 与 macOS 的开源桌面应用，录制 Zoom/Teams/飞书等会议与麦克风的音频，在本地完成转录与说话人分离，由所选 LLM 生成含主题、决议、待办与风险的结构化纪要，每条结论带时间戳可回听原话，并生成绑定引文的鱼骨图。支持中英混合识别、实时纪要、跨会议搜索、多格式导出（PDF/Word/SRT/Obsidian）与群机器人分享。转录可完全离线，纪要可通过 Ollama 离线生成；桌面安装包约 13 MB，语音模型首次启动另行下载。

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

- 本地转录与说话人分离，录音不上传，Ollama 可离线生成纪要
- 纪要每条带时间戳可回听原话，鱼骨图分支绑定引文并标记无证据结论
- 多种可换本地语音模型（X-ASR zh-en 默认、SenseVoice、Paraformer 等）
- 导出 PDF/Word/SRT/Obsidian，支持飞书/钉钉/企业微信群机器人推送

## 适用场景

- 希望录音不上传、在本地完成会议记录与待办提取
- 中英混合的线上会议需要区分说话人的文字记录
- 需要一个免费开源的 Otter.ai/飞书妙记类替代工具
- 复盘会议时按时间戳回听每个结论的原话依据

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L23: Tingo records the audio of Zoom, Teams, Google Meet, Tencent Meeting or Feishu calls together with your microphone,
> L27: - **Your audio stays on your computer.** Transcription and speaker diarization run locally. A cloud model receives 
> L33: Looking for a **free, open-source, local alternative to Otter.ai, Granola, Fireflies.ai or Fathom**, an AI meeting 

## 星数曲线

```mermaid
xychart-beta
    title "tancheng33/tingo 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 47 --> 58
    line [48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 57]
```

2026-11-22 48 → 2026-12-21 57（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `85c2e4640642` · [字段定义](../../DATASET.md)*
