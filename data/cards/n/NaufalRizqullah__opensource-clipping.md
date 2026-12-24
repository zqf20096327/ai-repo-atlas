# NaufalRizqullah/opensource-clipping

⭐ 667 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/NaufalRizqullah/opensource-clipping) · [官网](https://naufalrizqullah.github.io/opensource-clipping/) · 个人维护

**给创作者和播客主：把长视频自动剪成带字幕的短视频**

基于 Python 的自动化视频剪辑流水线：读取 YouTube 等来源的长视频，用 Faster-Whisper 做词级转录，由 LLM 后端（默认 Gemini，可切换本地 llama.cpp Qwen3、自托管 vLLM、NVIDIA NIM 或 LiteLLM）挑选高光片段并生成元数据，配合 MediaPipe 人脸追踪自动取景、卡拉OK式 .ASS 字幕、Pexels B-roll、BGM 与自动缩略图，并通过 Pyannote 做说话人分离以支持播客分屏/镜头切换。支持自动上传 YouTube 与 Facebook Reels。可通过 Google Colab/Kaggle notebook、GitHub Pages 网页 Studio、托管 HTTP API 或 Python wheel 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Faster-Whisper 词级转录 + LLM 选择最多 30 个不重叠高光片段
- MediaPipe BlazeFace 人脸追踪自动取景与卡拉OK逐词字幕
- Pyannote 说话人分离支持播客分屏与镜头自动切换
- 浏览器 Studio（GitHub Pages）连接 Kaggle/Colab GPU 后端，无需本地环境

## 适用场景

- 把播客长视频自动切成竖屏短视频并定时发布到 YouTube/Facebook
- 无本地 GPU 时通过 Colab/Kaggle 运行剪辑流水线
- 为播客生成说话人分屏或自动跟拍镜头的画面
- 在自己的应用中通过 Python API 调用剪辑引擎

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L6:  Turn long-form videos into cinematic short clips with AI-powered highlights, karaoke subtitles, and auto-thumbnails
> L47: |**AI Transcriber**|Word-level transcription using **Faster-Whisper** (multilingual medium)|
> L48: |**AI Content Curator**|Analyzes video transcripts, selects highlights, and generates metadata using Google Gemini,

## 星数曲线

```mermaid
xychart-beta
    title "NaufalRizqullah/opensource-clipping 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 511 --> 681
    line [525, 539, 544, 553, 563, 568, 580, 589, 595, 604, 609, 616, 627, 631, 634, 636, 640, 646, 650, 653, 652, 656, 659, 662, 664, 667]
```

2026-11-25 525 → 2026-12-24 667（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `48d3d119caa9` · [字段定义](../../DATASET.md)*
