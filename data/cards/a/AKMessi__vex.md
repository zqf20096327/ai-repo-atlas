# AKMessi/vex

⭐ 100 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/AKMessi/vex) · 个人维护

**面向创作者的 AI 视频生成与剪辑 Studio，自然语言驱动**

以 Python 构建的终端/浏览器 AI 视频工具：可用自然语言从零生成视频，或导入素材后以英文指令完成剪辑。核心机制包括基于 FFmpeg 的安全编辑（原始素材不动、改工作副本）、时间线状态与 undo/redo、本地 Whisper 转写、Shorts Director 短视频规划，以及 Auto Visuals：用 Hyperframes/Remotion/Manim/Blender 生成解说性画面并经校验后合成。需 Python 3.11+ 与 FFmpeg；为 source-available、非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言驱动的剪辑：修剪、静音清理、自动调色、字幕烧录、格式转码
- 本地 Whisper 转写与字幕工作流，自动生成竖版 shorts
- Auto Visuals：以 Hyperframes/Remotion/Manim 生成转写对齐的自定义画面
- 多模型可配：默认 Gemini，也支持 Claude、Groq Qwen 及本地 OpenAI 兼容服务

## 适用场景

- 用英文指令修剪口播视频并去除停顿
- 把长播客自动切成多条带字幕的竖版短视频
- 为解说视频按转写内容自动插入配图与动画
- MOV 转 MP4 并压缩导出

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: Vex is a source-available, non-commercial AI video studio. Describe a video to
> L79: - Multi-provider ready: Gemini by default, Claude, Groq Qwen native vision, or local OpenAI-compatible providers wh
> L110: - Transcribe video locally with Whisper

## 星数曲线

```mermaid
xychart-beta
    title "AKMessi/vex 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-26", "2026-11-29"]
    y-axis "stars" 94 --> 102
    line [95, 96, 95, 98, 100, 101, 100]
```

2026-10-27 95 → 2026-11-29 100（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `63eecb704cc0` · [字段定义](../../DATASET.md)*
