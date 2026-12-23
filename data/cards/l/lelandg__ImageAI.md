# lelandg/ImageAI

⭐ 19 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lelandg/ImageAI) · 个人维护

**面向创作者的多服务商 AI 图像与视频生成桌面应用和 CLI**

基于 Qt/PySide6 的桌面应用与 CLI 工具，支持调用 Google Gemini、OpenAI GPT Image/DALL·E、Stability AI 及本地 Stable Diffusion 生成图像，并集成 Real-ESRGAN 放大。视频工作流提供文本到视频管线、事件溯源版本控制、FFmpeg/Veo 双渲染引擎、MIDI 同步卡拉OK。生成控制涵盖多参考图（Flexible/Strict 模式）、宽高比/分辨率系统、批量生成与费用估算；LLM 集成部分支持 OpenAI、Claude、Gemini、Ollama、LM Studio 做提示词增强。认证方式包括 API Key、Google Cloud 凭据与 Hugging Face token。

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

- 多服务商图像生成：Gemini、OpenAI GPT Image/DALL·E、Stability AI、本地 SD
- Real-ESRGAN AI 放大，自动检测 NVIDIA GPU 加速
- 视频管线：事件溯源版本控制、FFmpeg/Veo 双渲染引擎、MIDI 同步卡拉OK
- LLM 提示词增强支持 OpenAI/Claude/Gemini/Ollama/LM Studio

## 适用场景

- 调用不同云端或本地模型批量生成图像并追踪费用
- 制作带 MIDI 同步与歌词场景的 AI 卡拉OK视频
- 多参考图保持角色一致性生成图像
- 为照片书、漫画等出版物做专业排版

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L15: **ImageAI** is a powerful desktop application and CLI tool for AI image generation, video creation, and professiona
> L148: ### 🤖 LLM Integration (NEW!)
> L194: - **Complete Video Creation Pipeline** - Text to video with AI scene generation

## 星数曲线

```mermaid
xychart-beta
    title "lelandg/ImageAI 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-13", "2026-12-23"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-24 17 → 2026-12-23 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `724d0168f3f0` · [字段定义](../../DATASET.md)*
