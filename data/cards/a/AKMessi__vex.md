# AKMessi/vex

⭐ 101 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/AKMessi/vex) · 个人维护

**开发者用自然语言在终端/浏览器生成与剪辑视频**

Vex 是一个 source-available（非商业许可）的 AI 视频 studio，以 Python CLI 和 Web Studio 两种形态运行（vex / vex web --open）。用户用英文描述从零生成视频，或导入素材后要求剪辑。核心机制：LLM 解析指令生成 FFmpeg/Remotion/HyperFrames/Manim 等渲染计划，带项目状态管理（undo/redo、时间线历史）、转写驱动的自动 short/visual/调色工作流，以及本地 VideoUnderstandingGraph 评分与质量门禁。默认模型为 Gemini，可配置 Claude、Groq Qwen 或本地 OpenAI 兼容 provider；本地转写用 Whisper；依赖 FFmpeg。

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

- 自然语言驱动剪辑与生成，原始素材不动，编辑工作副本
- 支持 Whisper 本地转写、字幕烧录、静音清除、自动调色、竖版 shorts 工作流
- 可编排 Hyperframes/Manim/Remotion 生成解释性视觉并合成回主片
- 多 provider：默认 Gemini，可选 Claude、Groq Qwen、本地 OpenAI 兼容后端

## 适用场景

- 把播客长视频自动切成分条 shorts 并加字幕与钩子
- 用口述指令完成 trim、调色、压缩转码等日常剪辑
- 为解说视频自动生成配图动画与 B-roll
- 为讲解内容从提示词生成全新动画短片

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: Vex is a source-available, non-commercial AI video studio. Describe a video to
> L79: - Multi-provider ready: Gemini by default, Claude, Groq Qwen native vision, or local OpenAI-compatible providers wh

## 星数曲线

```mermaid
xychart-beta
    title "AKMessi/vex 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03"]
    y-axis "stars" 94 --> 102
    line [96, 95, 98, 100, 101, 100, 101, 101]
```

2026-10-31 96 → 2026-12-03 101（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `fc6601221770` · [字段定义](../../DATASET.md)*
