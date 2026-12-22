# Mereithhh/vanblog

⭐ 3,582 · TypeScript · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Mereithhh/vanblog) · [官网](https://vanblog.mereith.com) · 个人维护 · 中文 README

**自托管博客与无头 CMS，内置 AI 编辑与 Agent 管理**

以 Docker 容器运行的自托管博客系统与无头 CMS，提供 Markdown/富文本编辑、12 套主题、插件市场、评论管理与静态 HTML 渲染发布。AI 部分：草稿内选中段落做缩短/翻译并逐行比对修改、内置 VanBlog Agent 可按对话查找文章/建议标签/管理评论（默认编辑前询问）、通过 MCP 接入外部 AI 客户端操作站点，公开文章提供 Markdown 版本与 llms.txt。支持 SQLite，兼容既有 MongoDB 站点。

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

- 草稿内 AI 编辑：逐行比对修改，可接受或撤销
- 内置 VanBlog Agent 对话式管理文章、标签与评论
- 通过 MCP 暴露 50 个工具，供 Claude Code/Cursor/Codex 等客户端操作站点
- 公开文章输出 /post/:id.md、/llms.txt 与 feed 供 AI 工具读取

## 适用场景

- 搭建可完全自托管的个人博客或作品集站点
- 把现有前端接为无头 CMS 内容源
- 用对话式 Agent 批量整理文章标签与审核评论
- 让外部 AI 客户端通过 MCP 管理博客内容

## 场景标签

 · 领域:内容管理/博客

## 证据(README 行号)

> L7:  An open-source, self-hosted AI-native blog and headless CMS.
> L35: Use DeepSeek, OpenAI, Anthropic or a local Ollama model. You can also write in Markdown or rich text without a mode
> L44: 2. Start your blog. A new site can run in one Docker container with a local SQLite database. Existing MongoDB sites

## 星数曲线

```mermaid
xychart-beta
    title "Mereithhh/vanblog 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 3579 --> 3584
    line [3582, 3583, 3580, 3581, 3582, 3582]
```

2026-12-16 3,582 → 2026-12-22 3,582（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `66a351bbe3c2` · [字段定义](../../DATASET.md)*
