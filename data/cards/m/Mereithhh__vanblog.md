# Mereithhh/vanblog

⭐ 3,580 · TypeScript · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Mereithhh/vanblog) · [官网](https://vanblog.mereith.com) · 个人维护 · 中文 README

**自托管 AI 原生博客与无头 CMS：AI 编辑草稿与对话管理站点**

VanBlog 是可自托管的开源博客/无头 CMS：编辑器内选段让模型缩写或翻译并逐行对比修改，内置 VanBlog Agent 可按指令整理标签、管理评论（默认改动前询问），并通过 MCP 暴露 50 个工具供 Claude Code、Cursor 等外部客户端操作博客。支持 DeepSeek、OpenAI、Anthropic 或本地 Ollama 模型，也可不接模型纯手写。新站可单容器 + SQLite 运行，已有 MongoDB 站点可保留数据库；公开文章提供 Markdown 版本与 /llms.txt。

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

- 编辑器内选段生成修改并逐行对比草稿
- 内置 Agent 对话管理文章、标签与评论，改动前默认询问
- 内置 MCP server 提供 50 个工具供外部 AI 客户端接入
- 单 Docker 容器 + SQLite 即可运行，兼容已有 MongoDB

## 适用场景

- 搭建个人博客并用 AI 协助写作与排版
- 把已有前端接成无头 CMS，通过 API 拉取文章
- 用 Claude Code/Cursor 等客户端通过 MCP 管理博客内容
- 公开文章以 Markdown 和 llms.txt 供 AI 工具读取

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7:  An open-source, self-hosted AI-native blog and headless CMS.
> L32: Use DeepSeek, OpenAI, Anthropic or a local Ollama model. You can also write in Markdown or rich text without a mode
> L128: - **Keep your frontend.** Enable pure headless CMS mode under `/admin/site/setting?tab=cms` (or `VAN_BLOG_CMS_ONLY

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `25a6d34fe614` · [字段定义](../../DATASET.md)*
