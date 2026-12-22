# bluesky-social/diderot

⭐ 71 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/bluesky-social/diderot) · [官网](https://diderot.dev) · 组织维护

**自托管企业知识搜索问答：接入 Slack 与 agent 会话带引用回答**

Diderot 将 Slack、Discord、coding-agent 会话、Notion、Linear、Zendesk 和 Markdown 文件摄取进 Postgres 事件日志，嵌入到 Qdrant，运行一个带内联引用回答问题的 agent；回答通过 Slack 提及/私信、MCP server 和 HTTP API 提供。检索为纯向量方式，无重排器与关键词索引。每个事件带作用域权限，搜索按调用者权限过滤。通过 Docker Compose 或容器镜像部署，浏览器 /admin 管理。项目处于活跃开发期，版本间兼容性不保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 接入 Slack、Discord、coding-agent 会话、Notion、Linear、Zendesk、Markdown 文件夹等数据源
- MCP server 提供 retrieve/list/expand/attachment/ask 五个工具供自有 agent 使用
- 事件级权限作用域，每次搜索按调用者可见范围过滤
- admin UI 中可配置 OpenAI、Anthropic 或任意 OpenAI 兼容端点

## 适用场景

- 在 Slack 里 @diderot 提问组织沉淀的知识并获得引用出处
- 把自己的 coding agent 连到 diderot server 检索团队知识
- 自托管部署，对 Slack 私有频道等内容做权限可控的检索问答

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: Diderot answers questions about what your organization has written down. It
> L32: - **Ask.** An agent that calls `retrieve`, `list`, and `expand` over the
> L34:  channel (each thread is one conversation) or DM it, or use the MCP `ask`

## 星数曲线

```mermaid
xychart-beta
    title "bluesky-social/diderot 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 45 --> 73
    line [47, 50, 56, 59, 60, 62, 63, 64, 65, 66, 68, 70, 71, 71]
```

2026-11-23 47 → 2026-12-22 71（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d983521a7548` · [字段定义](../../DATASET.md)*
