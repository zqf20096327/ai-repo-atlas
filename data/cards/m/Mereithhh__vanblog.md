# Mereithhh/vanblog

⭐ 3,580 · TypeScript · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Mereithhh/vanblog) · [官网](https://vanblog.mereith.com) · 个人维护 · 中文 README

**自托管 AI 原生博客与无头 CMS，供博主用 AI 辅助写作与管理**

开源、自托管的博客与无头 CMS 系统：编辑器内支持选中段落由 AI 缩写/翻译并逐行对比修改，内置 VanBlog Agent 可通过对话查找旧文、整理标签、管理评论（编辑/发布/审核前默认询问）。通过 MCP 可接入外部 AI 客户端操作博客（当前提供 50 个工具）；公开文章提供 Markdown 版本与 /llms.txt、feed.json 等索引。支持 DeepSeek、OpenAI、Anthropic 或本地 Ollama 模型，也可完全不用模型。新站可单容器 + SQLite 运行，已有 MongoDB 站点可保留数据库；提供 12 主题与 12 内置插件。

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

- 编辑器内 AI 修改逐行对比，草稿保存后 ⌘J/Ctrl+J 唤起 Agent 讨论
- VanBlog Agent 对话式管理标签、评论，默认编辑前询问
- MCP 服务器提供 50 个工具，可接入 Claude Code/Cursor/Codex 等客户端
- 公开文章输出 Markdown 版本并支持 /llms.txt 供 AI 工具读取

## 适用场景

- 搭建个人博客并让 AI 辅助写作、翻译和整理标签
- 把已有前端接为无头 CMS，通过 API 导出文章
- 用外部 MCP 客户端以对话方式管理站点设置与评论审核
- 让搜索引擎和 AI 工具通过 llms.txt 与 Markdown 订阅读取文章

## 场景标签

`AI 写作` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  An open-source, self-hosted AI-native blog and headless CMS.
> L25: ## What makes VanBlog AI-native?
> L32: Use DeepSeek, OpenAI, Anthropic or a local Ollama model. You can also write in Markdown or rich text without a mode
> L37: 2. Start your blog. A new site can run in one Docker container with a local SQLite database. Existing MongoDB sites

## 星数曲线

```mermaid
xychart-beta
    title "Mereithhh/vanblog 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 3581 --> 3584
    line [3582, 3583]
```

2026-12-16 3,582 → 2026-12-17 3,583（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `489c48e8902f` · [字段定义](../../DATASET.md)*
