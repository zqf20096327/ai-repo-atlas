# AKMessi/vex

⭐ 103 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/AKMessi/vex) · 个人维护

**给创作者与开发者：自然语言驱动的 AI 视频生成与剪辑工具**

Vex 是一个 source-available（非商用许可）的 AI 视频工作室，可在浏览器或终端运行。用户用自然语言描述要生成的视频或对导入素材提出剪辑需求，Vex 通过 agent 执行裁剪、去静音、自动调色、字幕烧录、音频编辑、导出等操作，并可从脚本生成带旁白的动画解说片。机制上以 FFmpeg 执行实际编码，通过 Gemini/Claude/Groq 或本地 OpenAI 兼容后端驱动，支持 Hyperframes/Manim/Remotion 多种渲染器，内置本地 Video Understanding Graph 做剪辑评分与质量门槛。限制：许可为非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言驱动剪辑：trim、调色、去静音、字幕、导出等真实编辑操作，原片不动、编辑工作副本
- 从提示生成完整解说视频：旁白、字幕、多渲染器（Hyperframes/Manim/Remotion/Blender 模板）合成
- 转录驱动的自动 shorts 流水线：片段评分、竖屏重构、hook、元数据与质量门槛校验
- 多 provider：默认 Gemini，支持 Claude、Groq Qwen 及本地 OpenAI 兼容后端

## 适用场景

- 把播客长视频自动切成多条带字幕的竖屏 shorts
- 用英文描述对已有素材做剪辑、调色、加字幕
- 从提示词生成带旁白与动画的科普解说短片
- 为讲解视频自动生成语义对齐的 B-roll 与自定义视觉

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L10: Vex is a source-available, non-commercial AI video studio. Describe a video to
> L79: - Multi-provider ready: Gemini by default, Claude, Groq Qwen native vision, or local OpenAI-compatible providers wh

## 星数曲线

```mermaid
xychart-beta
    title "AKMessi/vex 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-15", "2026-12-18"]
    y-axis "stars" 99 --> 104
    line [100, 101, 100, 101, 103, 103]
```

2026-11-19 100 → 2026-12-18 103（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2cebb102344d` · [字段定义](../../DATASET.md)*
