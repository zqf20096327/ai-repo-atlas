# Rehan-nawroz/Xuemint-Studio

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Rehan-nawroz/Xuemint-Studio) · [官网](https://xuemint.xyz/) · 个人维护 · 中文 README

**桌面视频编辑器：AI agent 核心的一句话到时间线剪辑**

面向 Windows 的桌面视频编辑器（Electron + React），提供多轨时间线、实时预览、62 种视觉效果、调色、字幕转写（本地 Whisper）、Remotion 动态图形与 FFmpeg 导出（H.264/H.265/ProRes 等）。核心机制是把每个编辑动作定义为可校验的操作：内置聊天面板中的 agent、MCP 服务器（79 个工具）与 CLI 共用同一操作层，带修订检查、撤销日志与审计记录。用户自带 API key，数据全程本地运行；另有 AWS Lambda/Cloud Run 与浏览器 wasm 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个编辑操作（clip.add/trim 等）经 Zod schema 校验，带修订号检查与撤销日志
- MCP 服务器（stdio/HTTP，79 个工具）暴露同一套编辑操作给外部 agent
- 本地 Whisper 语音转写与字幕轨道、静音移除重剪
- 约 490 个现成素材块与预设，面板与 agent 工具共享同一目录

## 适用场景

- 输入一句话让 agent 自动铺剪辑、调色、加标题并渲染成片
- 通过 MCP 让外部 agent 驱动编辑器做批量或个性化渲染
- 导入 SRT/FCPXML/OTIO 等在多工具间迁移剪辑工程
- 制作动态图形短片并自动检查空帧与响度

## 场景标签

 · 领域:视频创作/桌面工具

## 证据(README 行号)

> L23: Xuemint Studio is a desktop video editor — timeline, live preview, tracks, effects, filters, captions, and a real r
> L48: - **Bring your own key.** Plug-and-play presets for OpenAI, Anthropic, Google Gemini, Groq, OpenRouter, Mistral, De
> L94: The key rule: **every change goes through one operation layer**, whether it comes from the UI, the chat, MCP, or th

## 星数曲线

```mermaid
xychart-beta
    title "Rehan-nawroz/Xuemint-Studio 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `ea7f7bbb5e7b` · [字段定义](../../DATASET.md)*
