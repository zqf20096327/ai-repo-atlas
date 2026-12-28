# hoodini/yuv-studio

⭐ 90 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/hoodini/yuv-studio) · [官网](https://yuv.ai) · 个人维护

**浏览器视频编辑器，AI agent 可通过 MCP 直接驱动剪辑**

本地运行的浏览器视频编辑器，将剪辑操作同时暴露为界面、REST API 与 99 个 MCP 工具，agent 发出的每一步操作实时反映在时间线上，可逐步撤销。支持剪切、静音移除、希伯来语与英语逐词高亮字幕、口播配音、竖屏重构图、背景移除、 Shorts 拆条与自动成片；字幕可用 faster-whisper 本地转录，或粘贴 OpenAI/Groq/ElevenLabs key 走云端。本机功能全部免费（AGPL-3.0），云托管版另行收费。需 Node.js 22+、ffmpeg/ffprobe 与 Chrome/Edge。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑器、REST API 与 99 个 MCP 工具共用同一套操作，agent 与人可做相同操作
- 希伯来语与英语字幕，逐词高亮，本地 faster-whisper 转录
- AI 自动剪辑：长视频拆条、自动成片、逐词删除剪辑文本
- 编辑器内置 AI 聊天，支持 Claude/OpenAI/Groq 等 key 或 Ollama/LM Studio 本地模型

## 适用场景

- 让 Claude Code/Cursor 等 agent 通过 MCP 替我完成剪辑、加字幕并导出
- 把长课/播客自动切成可发布的短视频并配希伯来语字幕
- 在浏览器里为多个客户维护品牌模板批量出片
- 无 agent 时用内置 AI 聊天逐步修改时间线

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L25: YUV.AI Studio makes **every edit an API call**. The same operations sit behind the editor, a REST API and 99 MCP to
> L28: - **Agent-native.** Not a chat bolted onto an editor: the editor *is* the API.

## 星数曲线

```mermaid
xychart-beta
    title "hoodini/yuv-studio 星数(近 15 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 0 --> 98
    line [4, 5, 40, 56, 61, 71, 79, 81, 83, 84, 85, 86, 89, 90, 90]
```

2026-11-29 4 → 2026-12-28 90（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `5d90bea02a2d` · [字段定义](../../DATASET.md)*
