# Mereithhh/vanblog

⭐ 3,582 · TypeScript · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/Mereithhh/vanblog) · [官网](https://vanblog.mereith.com) · 个人维护 · 中文 README

**给自托管博客站长的 AI 原生博客与 headless CMS**

自托管的博客与无头 CMS 系统，以 Docker 容器加 SQLite 或既有 MongoDB 运行，提供 12 套主题、12 个插件、Markdown 与富文本编辑、评论管理、图片存储（本地或 S3 兼容）。AI 部分：编辑器内按段生成改写并逐行对比、内置 VanBlog Agent 可检索文章/整理标签/管理评论（默认编辑前询问）、通过 MCP 接入外部 AI 客户端（提供 50 个工具）、公开文章输出 Markdown 版本与 /llms.txt 索引。不接模型也可纯手写并导出。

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

- 编辑器内按段落缩短/翻译并逐行对比 AI 改动
- 内置 VanBlog Agent，默认编辑/发布/审评前询问
- MCP 服务器提供 50 个工具，可接 Claude Code/Cursor/Codex
- 公开文章提供 /post/:id.md、/llms.txt 与 WebMCP 检索

## 适用场景

- 自托管个人博客并让 AI 辅助写作与标签整理
- 已有前端时把 VanBlog 当无头 CMS 拉取文章 API
- 用外部 MCP 客户端把提交记录转成草稿

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7:  An open-source, self-hosted AI-native blog and headless CMS.
> L32: Use DeepSeek, OpenAI, Anthropic or a local Ollama model. You can also write in Markdown or rich text without a mode
> L100: Use `GET /api/mcp` to check the available tools for your version. The current server provides 50, including draft 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ad832a5bb14d` · [字段定义](../../DATASET.md)*
