# lelandg/ImageAI

⭐ 19 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lelandg/ImageAI) · 个人维护

**面向创作者的多模型 AI 图像与视频生成桌面应用+CLI**

基于 Python/Qt 的桌面应用与命令行工具，调用多家云端与本地模型生成图像和视频：Google Gemini/Imagen/Veo、OpenAI GPT Image/DALL·E、Stability API 及本地 Stable Diffusion（支持 Hugging Face 模型浏览与下载）。提供 Real-ESRGAN 放大、参考图/风格控制、成本估算、历史与元数据记录，以及带 MIDI 同步与卡拉OK字幕的视频项目流水线。支持 API key、Google Cloud 等多种认证方式，跨 Windows/macOS/Linux 运行。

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

- 接入 Gemini、OpenAI、Stability API 与本地 Stable Diffusion 多类图像模型
- 支持 Real-ESRGAN AI 放大与 NVIDIA GPU 自动检测
- LLM 提示词增强：可选 GPT-5、Claude、Gemini、Ollama、LM Studio
- 视频项目流水线含版本控制、FFmpeg 渲染与 MIDI 同步

## 适用场景

- 用多家人云模型批量生成并管理 AI 图像
- 本地运行 Stable Diffusion 而不依赖 API key
- 制作带歌词字幕与 MIDI 同步的 AI 视频
- 排版生成照片书、漫画等出版物

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L15: **ImageAI** is a powerful desktop application and CLI tool for AI image generation, video creation, and professiona
> L32: - **Local Stable Diffusion** - Run models locally without API keys (GPU recommended)
> L155: - **Multi-Provider Support** - OpenAI GPT-5, Claude, Gemini, Ollama, LM Studio

## 星数曲线

```mermaid
xychart-beta
    title "lelandg/ImageAI 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-29"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-30 18 → 2026-12-29 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `087e942e55e4` · [字段定义](../../DATASET.md)*
