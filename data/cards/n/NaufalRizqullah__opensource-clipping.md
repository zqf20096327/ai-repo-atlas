# NaufalRizqullah/opensource-clipping

⭐ 684 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/NaufalRizqullah/opensource-clipping) · [官网](https://naufalrizqullah.github.io/opensource-clipping/) · 个人维护

**把长视频/播客自动剪成 AI 高光短视频并自动上传的工具**

端到端自动剪辑管线：输入 YouTube 链接或本地 MP4，用 Faster-Whisper 做词级转写、Pyannote 做说话人分离，由 AI 提供方（Gemini 默认，可选 NVIDIA NIM/自托管 vLLM/LiteLLM）挑选高光片段，输出卡拉OK字幕、人脸追踪取景、B-roll、缩略图等成品，并支持 YouTube/Facebook 自动上传。依赖 Python 3.10+ 与 FFmpeg；推荐无本地 GPU 时经 Google Colab/Kaggle 运行，提供 Web Studio 前端、Managed Studio HTTP API 与 Python wheel 三种使用方式。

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

- Faster-Whisper 词级转写 + Pyannote 说话人分离驱动分屏/切镜
- AI 高光筛选与元数据生成支持 Gemini/NVIDIA NIM/vLLM/LiteLLM 多后端
- MediaPipe BlazeFace 人脸追踪取景与词级卡拉OK ASS 字幕
- GitHub Pages Studio 连接 Kaggle/Colab 后端的浏览器 GUI

## 适用场景

- 把长视频或播客自动切成竖屏短视频
- 为高光片段生成多平台标题与描述并定时上传
- 没有本地 GPU 时通过 Colab/Kaggle 跑剪辑管线

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Ultimate AI Auto-Clipper &amp; Teaser Generator
> L29: |**YouTube replay heatmap**|The AI uses the moments viewers replay most to find highlights, then checks the transcr
> L31: |**AI Content Curator**|Analyzes video transcripts, selects highlights, and generates metadata using Google Gemini,

## 星数曲线

```mermaid
xychart-beta
    title "NaufalRizqullah/opensource-clipping 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 541 --> 689
    line [553, 563, 568, 580, 589, 595, 604, 609, 616, 627, 631, 634, 636, 640, 646, 650, 653, 652, 656, 659, 662, 664, 667, 670, 675, 677]
```

2026-11-28 553 → 2026-12-27 677（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `428659cd015f` · [字段定义](../../DATASET.md)*
