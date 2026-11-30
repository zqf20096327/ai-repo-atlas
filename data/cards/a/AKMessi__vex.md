# AKMessi/vex

⭐ 101 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/AKMessi/vex) · 个人维护

**浏览器或终端里的自然语言 AI 视频生成与剪辑工具**

Vex 是一个 source-available、非商用的 AI 视频工作室：可用英文描述从零生成视频，或导入素材后用自然语言提出剪辑要求。基于 Python 3.11 与 FFmpeg，提供终端 CLI 和 Studio 网页两种入口。功能覆盖剪辑、调色、字幕、音频、转录（本地 Whisper）、竖版 shorts 流水线，以及由 LLM 规划的自动视觉素材生成（HyperFrames/Manim/Remotion/Blender 渲染器）。原始素材不被改动，编辑作用于项目副本并保留时间线历史。默认使用 Gemini，可配置其他提供商。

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

- 自然语言驱动剪辑：静音清理、自动调色、字幕感知缩放等以可复放项目状态执行
- 本地 Whisper 转录并生成 transcript.txt/.srt，支持字幕烧录与高光切片
- Shorts Director 自动生成竖版短视频：高光选择、竖版重构、排名与元数据
- Auto Visuals：从转录内容规划并生成定制视觉素材，经质量门槛验证后合成

## 适用场景

- 用自然语言完成去静音、调色、加字幕等常规剪辑
- 把长播客自动切成带字幕的竖版短视频
- 为讲解类视频自动生成与旁白对齐的配图动画
- 转换与压缩视频格式（如 MOV 转 MP4）

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3:  AI video generation and editing from your browser or terminal.
> L10: Vex is a source-available, non-commercial AI video studio. Describe a video to
> L79: - Multi-provider ready: Gemini by default, Claude, Groq Qwen native vision, or local OpenAI-compatible providers wh

## 星数曲线

```mermaid
xychart-beta
    title "AKMessi/vex 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 94 --> 102
    line [95, 96, 95, 98, 100, 101, 100, 101]
```

2026-10-28 95 → 2026-11-30 101（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `81da6481317d` · [字段定义](../../DATASET.md)*
