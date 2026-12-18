# NaufalRizqullah/opensource-clipping

⭐ 653 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/NaufalRizqullah/opensource-clipping) · [官网](https://naufalrizqullah.github.io/opensource-clipping/) · 个人维护

**把长视频/播客自动剪辑成短片的 AI 管道工具**

面向视频创作者的开源自动剪辑管道：用 Faster-Whisper 做词级转录，由 LLM（默认 Gemini，可切换 NVIDIA NIM、自托管 vLLM、LiteLLM）从完整转录中选取最多 30 个不重叠高光片段，再经 FFmpeg 合成竖屏短片，包含 MediaPipe 人脸追踪取景、卡拉OK式逐词字幕、Pexels B-roll、Pyannote 说话人分屏、edge-tts 旁白，并支持自动上传 YouTube/Facebook。可通过 Colab/Kaggle 笔记本或本地 Python 运行，另提供 GitHub Pages 的浏览器控制台连接远程 GPU 后端。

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

- Faster-Whisper 词级转录 + LLM 高光选取与元数据生成
- MediaPipe BlazeFace 人脸追踪智能取景与防抖
- Pyannote 说话人分离支持播客分屏/镜头切换
- 自动上传 YouTube 与 Facebook Reels 并支持定时发布

## 适用场景

- 把长视频和播客批量切成竖屏短视频
- 为 YouTube Shorts/TikTok 自动生成字幕与缩略图
- 无本地 GPU 时在 Colab/Kaggle 上运行剪辑管道
- 剪辑完成后自动定时发布到 YouTube/Facebook

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  Ultimate AI Auto-Clipper &amp; Teaser Generator
> L6:  Turn long-form videos into cinematic short clips with AI-powered highlights, karaoke subtitles, and auto-thumbnails
> L48: |**AI Content Curator**|Analyzes video transcripts, selects highlights, and generates metadata using Google Gemini,

## 星数曲线

```mermaid
xychart-beta
    title "NaufalRizqullah/opensource-clipping 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 342 --> 681
    line [370, 450, 479, 499, 516, 525, 539, 544, 553, 563, 568, 580, 589, 595, 604, 609, 616, 627, 631, 634, 636, 640, 646, 650, 653]
```

2026-11-19 370 → 2026-12-18 653（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b677b3df832b` · [字段定义](../../DATASET.md)*
