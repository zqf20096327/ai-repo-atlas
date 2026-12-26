# NaufalRizqullah/opensource-clipping

⭐ 677 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/NaufalRizqullah/opensource-clipping) · [官网](https://naufalrizqullah.github.io/opensource-clipping/) · 个人维护

**把长视频/播客自动切成带字幕特效的短视频片段的工具**

端到端视频自动剪辑流水线：下载 YouTube 源视频后，用 Faster-Whisper 做词级转录，Gemini/NVIDIA NIM/vLLM/LiteLLM 分析转录文本挑选高光片段并生成元数据，MediaPipe 做人脸跟踪构图，Pyannote 做说话人分离支持播客分屏/切镜头，经 FFmpeg 渲染卡拉OK字幕、B-Roll、BGM 与缩略图，并可选自动上传 YouTube/Facebook。提供 Colab/Kaggle 笔记本、浏览器端 Web Studio 与 Python API 三种使用方式；Kaggle vLLM 预设标注为实验性且验证未完成。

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

- Faster-Whisper 词级转录 + LLM 高光挑选与元数据生成
- Pyannote 说话人分离驱动的播客分屏与镜头切换
- MediaPipe BlazeFace 人脸跟踪自动构图
- Web Studio 浏览器界面连接 Kaggle/Colab 后端

## 适用场景

- 把长视频自动切成适合短视频平台的竖屏片段
- 给播客生成自动分屏与说话人切换的剪辑
- 批量生成带高亮字幕和缩略图的宣传片头

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L43: |**AI Transcriber**|Word-level transcription using **Faster-Whisper** (multilingual medium)|
> L44: |**AI Content Curator**|Analyzes video transcripts, selects highlights, and generates metadata using Google Gemini,
> L6:  Turn long-form videos into cinematic short clips with AI-powered highlights, karaoke subtitles, and auto-thumbnails

## 星数曲线

```mermaid
xychart-beta
    title "NaufalRizqullah/opensource-clipping 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 531 --> 688
    line [544, 553, 563, 568, 580, 589, 595, 604, 609, 616, 627, 631, 634, 636, 640, 646, 650, 653, 652, 656, 659, 662, 664, 667, 670, 675]
```

2026-11-27 544 → 2026-12-26 675（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ba7158daff51` · [字段定义](../../DATASET.md)*
