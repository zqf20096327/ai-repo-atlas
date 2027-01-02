# hoodini/yuv-studio

⭐ 106 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/hoodini/yuv-studio) · [官网](https://yuv.ai) · 个人维护

**浏览器视频编辑器，AI agent 可通过 MCP 工具直接驱动剪辑**

一个在浏览器本地运行的开源视频编辑器，提供剪辑、希伯来语/英语字幕、配音、竖屏重构图、背景移除与导出等功能。核心机制是把编辑器操作同时暴露为 REST API 与 140 个 MCP 工具，使 Claude Code、Codex、Cursor 等 agent 可以远程驱动编辑并实时看到时间线更新；也可用编辑器内置 AI 聊天（自带模型 key 或 Ollama/LM Studio 本地模型）。本地运行在 127.0.0.1，AGPL-3.0 许可，云端托管版本另行收费。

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

- 140 个 MCP 工具与 REST API 覆盖编辑器全部操作
- 支持 Claude Code、Codex、Cursor、VS Code、Gemini CLI 等 agent 接入
- 本地转写（faster-whisper）或云端 key 生成希伯来语/英语字幕
- 本地功能全部免费（AGPL-3.0），仅云服务收费

## 适用场景

- 用自然语言让 agent 完成剪辑、加字幕、导出成片
- 为长视频自动生成 Reels/Shorts/ TikTok 片段
- 希伯来语内容的字幕与从右到左排版处理

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: ### The open-source video editor your AI agent can drive.
> L25: YUV.AI Studio makes **every edit an API call**. The same operations sit behind the editor, a REST API and 140 MCP t
> L89: |🔌 **MCP + REST**|140 MCP tools and a REST API over the same operations. Claude Code, Claude Desktop, Codex, Cursor

## 星数曲线

```mermaid
xychart-beta
    title "hoodini/yuv-studio 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 99
    line [5, 40, 56, 61, 71, 79, 81, 83, 84, 85, 86, 89, 90, 91, 91]
```

2026-12-04 5 → 2027-01-02 91（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `845849f9c056` · [字段定义](../../DATASET.md)*
