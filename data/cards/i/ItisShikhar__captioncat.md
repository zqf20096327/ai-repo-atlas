# ItisShikhar/captioncat

⭐ 19 · TypeScript · MIT · 推送 2026-11-06 · [GitHub](https://github.com/ItisShikhar/captioncat) · [官网](https://itisshikhar.github.io/captioncat/captioncat-preset-studio/) · 个人维护

**给开发者/创作者程序化设计、动画化并渲染视频字幕的引擎**

npm 包形式的字幕引擎：从视频/音频读取内容，可用内置 36 个预设或自定义 JSON 预设（ECS 格式）定义字体、布局、动画、效果与背景，用 Skia Canvas 渲染帧、FFmpeg 合成输出字幕视频、独立字幕影片、PNG 序列及 ASS/SRT/VTT/JSON 文件。无转录时按优先级调用 OpenAI/ElevenLabs/Sarvam 等转录服务商并自动回退，API key 经环境变量配置。附单文件 HTML 的 Preset Studio 可视化编辑器，Node.js 22+ 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个内置字幕预设，支持自定义 JSON/ECS 预设
- 直接从视频/音频转录（OpenAI/ElevenLabs/Sarvam，按优先级回退）
- 多输出：字幕视频、独立字幕影片、PNG 序列、ASS/SRT/VTT/JSON
- 附浏览器本地运行的 Preset Studio 可视化预设编辑器

## 适用场景

- 给短视频自动生成带动画效果的烧录字幕
- 把转录结果按可复用预设批量渲染成字幕视频
- 导出 ASS/SRT/VTT 供播放器或剪辑流程使用
- 设计并导出自定义字幕样式预设给后续渲染复用

## 场景标签

 · 领域:视频/媒体工具

## 证据(README 行号)

> L27: **captioncat is an open-source engine for designing, animating, and rendering expressive captions for videos and au
> L89: - **AI-ready** - Transcribe directly from video or audio using supported transcription providers like OpenAI, Eleve

## 星数曲线

```mermaid
xychart-beta
    title "ItisShikhar/captioncat 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-13", "2026-12-25"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-26 18 → 2026-12-25 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `860484a0a805` · [字段定义](../../DATASET.md)*
