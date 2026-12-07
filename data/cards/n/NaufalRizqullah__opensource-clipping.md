# NaufalRizqullah/opensource-clipping

⭐ 609 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/NaufalRizqullah/opensource-clipping) · [官网](https://naufalrizqullah.github.io/opensource-clipping/) · 个人维护

**把长视频/播客自动切条成带字幕的短视频的 AI 工具**

面向视频与播客创作者的开源 AI 切条管线：读取 YouTube/TikTok 等来源视频，用 Faster-Whisper 做词级转写，由 AI 提供者（Gemini 默认，可选 NVIDIA NIM、自托管 vLLM、LiteLLM）挑选亮点并生成元数据，再经 MediaPipe 人脸追踪自动取景、生成卡拉OK式逐词字幕、B-Roll 混剪、缩略图与 BGM，并可自动上传到 YouTube 与 Facebook Reels。运行依赖 Python 3.10+、FFmpeg，推荐 CUDA GPU，另提供 Colab/Kaggle 笔记本与浏览器 Studio 前端。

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

- Faster-Whisper 词级转写与 Pyannote 说话人分离，支持播客分屏/镜头切换
- AI 亮点挑选与元数据生成，支持 Gemini/NVIDIA NIM/vLLM/LiteLLM 多后端
- MediaPipe BlazeFace 人脸追踪自动取景与防抖算法
- GitHub Pages 浏览器 Studio 连接 Kaggle/Colab 后端，无需本地部署

## 适用场景

- 把播客长视频批量切条为 9:16 短视频
- 生成带逐词卡拉OK字幕和自动缩略图的短视频
- 自动上传剪辑片段到 YouTube 并定时发布
- 无本地 GPU 时用 Colab 跑通整条切条流程

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L41: |**AI Transcriber**|Word-level transcription using **Faster-Whisper** (large-v3)|
> L42: |**AI Content Curator**|Analyzes video transcripts, selects highlights, and generates metadata using Google Gemini,
> L225: |`--ai-provider`|`gemini`|AI provider for analysis (`gemini`, `nvidia`, `vllm`, or `litellm`). See provider settin

## 星数曲线

```mermaid
xychart-beta
    title "NaufalRizqullah/opensource-clipping 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 143 --> 651
    line [185, 219, 233, 240, 247, 257, 265, 285, 299, 309, 370, 450, 479, 499, 516, 525, 539, 544, 553, 563, 568, 580, 589, 595, 604, 609, 609]
```

2026-11-07 185 → 2026-12-07 609（+424）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2440dd3eab3b` · [字段定义](../../DATASET.md)*
