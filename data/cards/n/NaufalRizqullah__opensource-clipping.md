# NaufalRizqullah/opensource-clipping

⭐ 693 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/NaufalRizqullah/opensource-clipping) · [官网](https://naufalrizqullah.github.io/opensource-clipping/) · 个人维护

**把长视频/播客自动剪成短片的 AI 工具，面向内容创作者**

一个 AI 自动剪辑流水线：读取长视频后用 Faster-Whisper 做词级转录，结合 YouTube 回放热区与转写内容选取高光片段，再经 MediaPipe 人脸追踪自动构图、生成卡拉OK逐词字幕、B-Roll 混剪、配音、缩略图，并可自动上传 YouTube/Facebook。支持 Google Colab 运行与 GitHub Pages 浏览器 Studio 面板，通过 Gemini/NVIDIA NIM/自托管 vLLM/LiteLLM 多种 AI 提供方切换，本地运行需 Python 3.10+、FFmpeg，推荐 CUDA GPU（Whisper 有 CPU 回退）。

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

- Faster-Whisper 词级转录 + 回放热区/转写双通道高光选取
- MediaPipe BlazeFace 人脸追踪自动构图与 Pyannote 说话人分离分屏
- 卡拉OK逐词字幕、B-Roll、配音、缩略图到自动上传的端到端流水线
- 浏览器 Studio 面板通过 ngrok 连接 Kaggle/Colab GPU 后端

## 适用场景

- 把播客长视频批量切成 9:16 短视频并自动排期发布
- 游戏直播录像自动裁剪出高光片段
- 无本地 GPU 时在 Colab 上跑剪辑流水线
- 通过 Ollama 本地模型免去付费云 API 做高光选择

## 场景标签

`图像视频处理` `人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L30: |**YouTube replay heatmap**|The AI uses the moments viewers replay most to find highlights, then checks the transcr
> L32: |**AI Content Curator**|Analyzes video transcripts, selects highlights, and generates metadata using Google Gemini,
> L63: If you don't have a local GPU, the easiest way to run this pipeline is via **Google Colab**.

## 星数曲线

```mermaid
xychart-beta
    title "NaufalRizqullah/opensource-clipping 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 556 --> 705
    line [568, 580, 589, 595, 604, 609, 616, 627, 631, 634, 636, 640, 646, 650, 653, 652, 656, 659, 662, 664, 667, 670, 675, 677, 684, 693]
```

2026-12-01 568 → 2026-12-30 693（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a4f7fc6a7b3a` · [字段定义](../../DATASET.md)*
