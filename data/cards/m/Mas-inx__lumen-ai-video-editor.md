# Mas-inx/lumen-ai-video-editor

⭐ 28 · TypeScript · MIT · 推送 2026-11-17 · [GitHub](https://github.com/Mas-inx/lumen-ai-video-editor) · [官网](https://github.com/Mas-inx/lumen-ai-video-editor/releases/latest) · 个人维护

**开源 Windows AI 视频编辑器：Copilot 可看可听并直接剪辑时间线**

基于 Electron 44 + React 的 Windows 桌面视频编辑器，提供磁性时间线、关键帧、转场、调色、多机位、代理剪辑与帧精确导出等常规剪辑能力。AI 部分包括 Copilot（157 个类型化剪辑工具、MCP server/client）、设备端 Whisper 转写与字幕、设备端抠像与降噪、Blender/HyperFrames 动态图形。模型接入为自带密钥模式：Claude Code、Codex、Anthropic/OpenAI/Gemini/OpenRouter API 或本地 Ollama/LM Studio。媒体本地处理不上传，密钥经 Windows DPAPI 加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 157 个类型化剪辑工具构成 AI 可调用动作集，每次修改可撤销
- 设备端 Whisper 语音转写在 GPU 上运行，媒体不上传
- 自身作为 MCP server，任意 MCP agent 可驱动编辑器
- Copilot 可渲染帧自检、生成 contact sheet 浏览整段时间线

## 适用场景

- 用自然语言让 AI 去停顿、加字幕、按节拍切 B-roll
- 在本地离线完成语音转写与字幕，媒体不出本机
- 日常视频剪辑后由 AI 补完调色、转场等步骤
- 生成竖版 Reels 画面并逐层重排

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: Lumen is a desktop video editor where the AI isn't a chatbot bolted onto a timeline. It watches your edit frame by f
> L33: - **Bring your own brain.** Use the Claude Code or Codex you already pay for, an API key from any major provider, o
> L34: - **Local-first.** Media is edited in place and never uploaded. Speech-to-text runs on your GPU with Whisper. No ac

## 星数曲线

```mermaid
xychart-beta
    title "Mas-inx/lumen-ai-video-editor 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20 --> 29
    line [21, 22, 23, 24, 25, 26, 27, 28, 27, 28]
```

2026-11-27 21 → 2026-12-26 28（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `fa0471d37980` · [字段定义](../../DATASET.md)*
