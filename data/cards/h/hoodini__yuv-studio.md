# hoodini/yuv-studio

⭐ 85 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/hoodini/yuv-studio) · [官网](https://yuv.ai) · 个人维护

**AI agent 可通过 MCP 驱动的浏览器视频编辑器**

本地运行的浏览器视频编辑器，覆盖剪切、去静音、文本剪辑、希伯来语/英语逐词高亮字幕、翻译字幕、配音与声音克隆、竖屏跟随人脸重构图、背景移除、模板与品牌套件、MP4 导出。核心机制是把全部编辑操作同时暴露为 REST API 与 63 个 MCP 工具，Claude Code/Codex/Cursor 等 agent 可实时驱动编辑器并逐步回放变更；也可用编辑器内置聊天，需自备模型 key 或接 Ollama/LM Studio。依赖 Node.js 22+、ffmpeg、Chrome/Edge。AGPL-3.0，另有商业许可与付费 Pro 版计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 63 个 MCP 工具与 REST API 暴露同一套编辑操作，agent 可实时驱动编辑器
- 希伯来语与英语字幕：本地 faster-whisper 转录、逐词高亮、9 种样式、翻译双语层
- Shorts finder 选取长视频片段、竖屏跟随人脸重构图、本地 GPU 背景移除
- 本地运行于 127.0.0.1，素材不离开本机，无水印与导出限制

## 适用场景

- 让 Claude Code/Cursor 等 agent 帮我剪视频、加字幕并导出
- 为长视频自动生成 Reels/TikTok 竖屏短片并加双语字幕
- 在本地离线处理素材，不把视频上传云端

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L25: YUV.AI Studio makes **every edit an API call**. The same operations sit behind the editor, a REST API and 63 MCP to
> L28: - **Agent-native.** Not a chat bolted onto an editor: the editor *is* the API.
> L70: No agent? The editor has its own AI chat: bring a key for Claude, OpenAI, Grok, Groq, OpenRouter or Together, or ru

## 星数曲线

```mermaid
xychart-beta
    title "hoodini/yuv-studio 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 93
    line [3, 4, 5, 40, 56, 61, 71, 79, 81, 83, 84, 85]
```

2026-11-25 3 → 2026-12-22 85（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `847dcdaa40c6` · [字段定义](../../DATASET.md)*
