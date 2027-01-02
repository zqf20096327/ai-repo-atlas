# skyhong2002/localplaud

⭐ 12 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/skyhong2002/localplaud) · [官网](https://skyhong2002.github.io/localplaud/) · 个人维护

**为 Plaud 录音提供自托管的转写、笔记、思维导图与溯源问答**

从 Plaud 设备同步原始音频（或直接上传音频文件），在自有硬件上运行处理流程：Whisper large-v3-turbo 语音识别、pyannote 说话人分离（可命名、可内联纠错并保留原始 ASR 对照）、按模板生成笔记、对话思维导图，以及带编号引用并跳转到音频时刻的全库问答。每阶段可自选本地、自建 worker 或云厂商运行。需 Python 3.11+、ffmpeg、uv 和 Ollama；默认绑定 127.0.0.1，项目处于活跃开发状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Whisper large-v3-turbo + pyannote 说话人分离，支持改名与逐段纠错
- 全库问答答案带编号引用，可跳转到对应音频时刻
- 每阶段可自选本地/自建 worker/云厂商运行 AI
- 导出 TXT/SRT/VTT/DOCX/PDF/Markdown，支持 AutoFlow 自动化

## 适用场景

- 把 Plaud 录音自动转成可编辑的带说话人标签转写稿
- 按自己的模板为会议录音批量生成笔记和思维导图
- 在不使用付费 Intelligence 计划的情况下处理录音
- 无 Plaud 设备时直接上传音频文件做转写与问答

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5:  Turn Plaud recordings into editable transcripts, useful notes, and answers you can trace.
> L31: Shown above: Whisper large-v3-turbo plus pyannote diarization. Click any line to seek, rename
> L47: Answers cite the recordings they came from; each citation jumps to the moment in the audio.

## 星数曲线

```mermaid
xychart-beta
    title "skyhong2002/localplaud 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-20", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-14 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `0bcaa1a97959` · [字段定义](../../DATASET.md)*
