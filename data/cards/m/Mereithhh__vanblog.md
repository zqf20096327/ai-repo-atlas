# Mereithhh/vanblog

⭐ 3,582 · TypeScript · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Mereithhh/vanblog) · [官网](https://vanblog.mereith.com) · 个人维护 · 中文 README

**自托管的 AI 原生博客与无头 CMS，供博主/站长写作与站点管理**

VanBlog 是一个可自托管的开源博客与无头 CMS 平台：编辑器支持段落级 AI 改写（缩短/翻译）并逐行比对改动，内置 VanBlog Agent 可在对话中整理标签、管理评论与草稿；通过 MCP 暴露 50 个工具供 Claude Code、Cursor 等外部客户端操作站点，并提供 /llms.txt、Markdown 版文章等面向 AI 工具的内容格式。技术栈为 Next.js/Node.js，新站点单 Docker 容器加 SQLite 即可运行，旧 MongoDB 站点可继续沿用；不接模型时仍可用 Markdown/富文本写作。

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

- 编辑器内段落级 AI 改写与逐行 diff 比对，内置 Agent 默认编辑前先征求确认
- 内置 MCP 服务端提供 50 个工具，支持外部客户端以 API token 权限操作博客
- 公开文章提供 /llms.txt、/post/:id.md 与 feed.json 等机器可读格式
- 12 套主题、12 个内置插件，支持纯无头 CMS 模式与 webhook 触发外部构建

## 适用场景

- 搭建个人/研究博客，用对话让 Agent 整理标签与管理评论
- 已有前端时把 VanBlog 当无头 CMS，经 API 导出文章
- 在编辑器中用 AI 改写段落并逐行审阅后保存草稿
- 让 Claude Code 等 MCP 客户端批量处理提交为草稿

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7:  An open-source, self-hosted AI-native blog and headless CMS.
> L32: Use DeepSeek, OpenAI, Anthropic or a local Ollama model. You can also write in Markdown or rich text without a mode
> L41: 2. Start your blog. A new site can run in one Docker container with a local SQLite database. Existing MongoDB sites

## 星数曲线

```mermaid
xychart-beta
    title "Mereithhh/vanblog 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 3579 --> 3584
    line [3582, 3583, 3580, 3581, 3582]
```

2026-12-16 3,582 → 2026-12-21 3,582（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `6faafcde0df7` · [字段定义](../../DATASET.md)*
