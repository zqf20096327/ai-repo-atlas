# NaufalRizqullah/opensource-clipping

⭐ 563 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/NaufalRizqullah/opensource-clipping) · [官网](https://naufalrizqullah.github.io/opensource-clipping/) · 个人维护

**把长视频/播客自动剪辑成短片的 AI 视频流水线**

面向内容创作者的 AI 自动剪辑流水线：输入 YouTube/TikTok/Instagram 等视频链接，输出高光短片。机制包括 Faster-Whisper 词级转录、Gemini/NVIDIA NIM/自托管 vLLM 选择高光并生成元数据、MediaPipe 人脸追踪构图、Pyannote 说话人分离、卡拉OK字幕、B-Roll 插入、自动缩略图与背景音乐，并支持自动上传 YouTube/Facebook。运行需 Python 3.10+ 与 FFmpeg，推荐 Colab/Kaggle GPU 运行，另提供 GitHub Pages 的 Web Studio 界面。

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

- Faster-Whisper 词级转录 + LLM 高光选择与元数据生成
- MediaPipe 人脸追踪自动构图与 Pyannote 说话人分屏/镜头切换
- 卡拉OK字幕、B-Roll 插入、钩子预告与自动缩略图
- 自动上传 YouTube/Facebook，支持定时发布

## 适用场景

- 把长视频和播客批量转成 9:16 短片
- 为高光片段自动生成字幕与标题元数据
- 无需本地 GPU，在 Colab/Kaggle 上跑剪辑流水线
- 剪辑完成后自动发布到 YouTube/Facebook

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L6:  Turn long-form videos into cinematic short clips with AI-powered highlights, karaoke subtitles, and auto-thumbnails
> L42: |**AI Content Curator**|**Google Gemini**, **NVIDIA NIM**, or self-hosted **vLLM** analyzes context, selects highli
> L165: |`--ai-provider`|`gemini`|AI provider for analysis (`gemini`, `nvidia`, or `vllm`). See provider settings.|

## 星数曲线

```mermaid
xychart-beta
    title "NaufalRizqullah/opensource-clipping 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 148 --> 600
    line [196, 197, 199, 201, 202, 204, 207, 185, 219, 233, 240, 247, 257, 265, 285, 299, 309, 370, 450, 479, 499, 516, 525, 539, 544, 553, 563]
```

2026-10-27 196 → 2026-11-29 563（+367）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `16506da1dec3` · [字段定义](../../DATASET.md)*
