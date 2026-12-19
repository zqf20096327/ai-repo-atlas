# Mereithhh/vanblog

⭐ 3,581 · TypeScript · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Mereithhh/vanblog) · [官网](https://vanblog.mereith.com) · 个人维护 · 中文 README

**自托管的 AI-native 博客与无头 CMS，支持 AI 辅助写作与管理**

VanBlog 是一个可自托管的开源博客与无头 CMS：编辑器支持选中段落由 AI 改写/翻译并逐行对比修改，内置 VanBlog Agent 可按对话查找文章、打标签、审核评论（默认编辑/发布/审核前需确认），并通过 MCP 暴露 50 个工具供外部客户端操作博客。写作不依赖模型也可用（Markdown/富文本并可随时导出），支持 12 套主题、12 个插件、S3 兼容图床、Waline 评论迁移，可开启纯无头 CMS 模式对接已有前端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑器内 AI 改写与逐行 diff 对比，⌘J/Ctrl+J 唤起 Agent 讨论
- 内置 VanBlog Agent 对话式管理文章标签与评论，操作前默认需确认
- MCP 服务器提供 50 个工具，可接入 Claude Code/Cursor/Codex 等外部客户端
- 公开文章提供 /llms.txt、/feed.json 与 /post/:id.md 的 Markdown 版本

## 适用场景

- 自托管个人博客或作品集站点
- 作为无头 CMS 为已有前端提供内容 API
- 用对话式 Agent 批量整理文章标签与审核评论
- 让 AI 客户端通过 MCP 读取和操作博客内容

## 场景标签

`AI 写作` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  An open-source, self-hosted AI-native blog and headless CMS.
> L32: Use DeepSeek, OpenAI, Anthropic or a local Ollama model. You can also write in Markdown or rich text without a mode

## 星数曲线

```mermaid
xychart-beta
    title "Mereithhh/vanblog 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3579 --> 3584
    line [3582, 3583, 3580, 3580]
```

2026-12-16 3,582 → 2026-12-19 3,580（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f6cbb8cbc1dd` · [字段定义](../../DATASET.md)*
