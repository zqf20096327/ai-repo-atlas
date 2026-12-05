# AKMessi/vex

⭐ 101 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/AKMessi/vex) · 个人维护

**用自然语言在浏览器或终端完成 AI 视频生成与剪辑**

Vex 是一个 source-available、非商业许可的 AI 视频工作室：可从零生成视频，也可导入素材后用英文指令完成剪辑。核心操作覆盖时间戳修剪、静音移除、自动调色、字幕烧录、转码压缩、长视频转 shorts 等，编辑在项目副本上进行以保护原始素材，支持时间线历史与撤销。默认使用 Gemini，也可配置 Claude、Groq Qwen 或本地 OpenAI 兼容提供商；依赖 FFmpeg，提供 Web Studio 与终端两种运行方式。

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

- 自然语言驱动的核心剪辑：修剪、调色、字幕、音频替换、静音清理、导出
- 本地 Whisper 转写与 transcript 驱动的 shorts/视觉素材生成流水线
- 可配置多提供商：Gemini 默认，Claude、Groq Qwen、本地 OpenAI 兼容后端
- 原创素材不被修改，编辑作用于可重建的项目工作副本

## 适用场景

- 用一句英文指令完成 trim、调色、加字幕等剪辑操作
- 把播客长视频自动切成带字幕和封面的竖屏 shorts
- 为讲解类视频按转写内容自动生成 B-roll 与动画插入
- MOV 转 MP4 并压缩等格式转换与编码任务

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: Vex is a source-available, non-commercial AI video studio. Describe a video to
> L79: - Multi-provider ready: Gemini by default, Claude, Groq Qwen native vision, or local OpenAI-compatible providers wh
> L110: - Transcribe video locally with Whisper

## 星数曲线

```mermaid
xychart-beta
    title "AKMessi/vex 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-05"]
    y-axis "stars" 94 --> 102
    line [96, 95, 98, 100, 101, 100, 101, 101]
```

2026-11-02 96 → 2026-12-05 101（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `baf9bfa20acf` · [字段定义](../../DATASET.md)*
