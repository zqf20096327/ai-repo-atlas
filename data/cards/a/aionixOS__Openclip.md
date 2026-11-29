# aionixOS/Openclip

⭐ 67 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/aionixOS/Openclip) · 个人维护

**本地运行的 AI 视频切片工具：YouTube URL 转短视频剪辑**

OpenClip 是一个开源、本地优先的视频切片引擎，用 Python (FastAPI) 后端与 Next.js 前端构建。流程为粘贴 YouTube URL，通过 yt-dlp 下载视频，提取字幕（手动/自动/Gemini/Whisper），使用 LLM 检测爆点片段，结合 MediaPipe 面部追踪与 FFmpeg 音频 RMS 说话人追踪，自动裁切成 9:16 竖版短视频并渲染导出。项目数据与视频均存储在本地（SQLite 与 /tmp），无需上传云端；使用需自备所选 LLM 提供商的 API key。项目由个人维护，处于早期开发阶段，路线图功能仍在建设中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- YouTube URL 一键下载→AI 爆点检测→自动切 9:16 短视频
- MediaPipe 面部追踪 + FFmpeg 音频 RMS 说话人追踪
- 字幕提取支持手动/自动/Gemini/Whisper 多级回退
- 全流程本地运行，数据不上云，免费无水印

## 适用场景

- 把 YouTube 长视频批量切成竖版短视频片段
- 本地处理视频，避免素材上传云端
- 生成带面部追踪的 9:16 格式剪辑

## 场景标签

`视频生成` `人脸识别` · 领域:内容生成

## 证据(README 行号)

> L7: > Open-source, local-first video clipping engine.
> L31: OpenClip is a **free, open-source, local-first** alternative to paid video clipping tools like OpusClip, Vidyo.ai, 
> L118: ✅ AI-driven viral hook detection (LLM)

## 星数曲线

```mermaid
xychart-beta
    title "aionixOS/Openclip 星数(近 19 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 30 --> 70
    line [33, 35, 33, 38, 37, 39, 41, 43, 46, 49, 50, 53, 54, 56, 59, 63, 65, 67, 67]
```

2026-10-27 33 → 2026-11-29 67（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c927eb314a00` · [字段定义](../../DATASET.md)*
