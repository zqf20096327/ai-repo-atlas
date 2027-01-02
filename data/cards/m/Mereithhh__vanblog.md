# Mereithhh/vanblog

⭐ 3,582 · TypeScript · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Mereithhh/vanblog) · [官网](https://vanblog.mereith.com) · 组织维护 · 中文 README

**自托管 AI 原生博客与无头 CMS，内置写作助手与 Agent**

VanBlog 是一个可自托管的开源博客平台与无头 CMS：编辑器支持 Markdown 与富文本、KaTeX/Mermaid 实时预览、版本恢复、评论管理，并提供 15 个主题与 12 个内置插件。AI 相关机制包括：在草稿中选中段落生成缩短/翻译等修改并逐行对比、内置 VanBlog Agent（默认在编辑、发布、审核评论前征询确认）、通过 MCP 接入外部客户端（提供 50 个工具）、以及面向外部 AI 工具的 /llms.txt 与 /post/:id.md Markdown 输出。可通过 Docker 单容器加本地 SQLite 部署，已有 MongoDB 站点可保留原数据库；不接模型时仍可纯手写并随时导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 草稿内 AI 编辑：选中段落缩短/翻译并逐行对比改动
- VanBlog Agent 管理标签、评论等博客事务，默认操作前征询确认
- MCP 服务端提供 50 个工具，可接入 Claude Code/Cursor/Codex
- 公开文章提供 Markdown 版本与 /llms.txt 供 AI 工具读取

## 适用场景

- 自托管个人博客并用 AI 辅助改稿与整理标签
- 已有前端时把 VanBlog 当无头 CMS 拉取文章
- 通过 MCP 让外部 AI 客户端代管博客草稿与评论
- 迁移已有 Waline 评论与 MongoDB 博客数据

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7:  An open-source, self-hosted AI-native blog and headless CMS.
> L30: - **Edit in place.** Select a paragraph, shorten or translate it, then compare the changes line by line. Save your 
> L35: Use DeepSeek, OpenAI, Anthropic or a local Ollama model. You can also write in Markdown or rich text without a mode

## 星数曲线

```mermaid
xychart-beta
    title "Mereithhh/vanblog 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3578 --> 3584
    line [3582, 3583, 3580, 3581, 3582, 3579, 3581, 3582, 3583, 3582, 3582]
```

2026-12-16 3,582 → 2027-01-02 3,582（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `71e7d5491199` · [字段定义](../../DATASET.md)*
