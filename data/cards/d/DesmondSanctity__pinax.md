# DesmondSanctity/pinax

⭐ 15 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/DesmondSanctity/pinax) · [官网](https://pinax.dev) · 个人维护

**把公开文档站点变成本地 MCP 服务器的 Go CLI**

Go 编写的命令行工具：爬取公开文档站点、建立本地全文索引，并通过 MCP 协议向客户端（Claude Code、Cursor、OpenCode 等）暴露六个工具（列出文档、列章节、全文搜索、取章节、实时取页、变更对比）。搜索在本地文本索引上进行，页面实时从源站抓取并缓存于 SQLite；无嵌入模型、无云端依赖，单个静态二进制运行。渲染 JS 站点需配置 Jina Reader 的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 公开文档站点一键索引为本地 MCP server
- 六个 MCP 工具：搜索、章节浏览、实时取页、变更对比
- 全文搜索本地运行，无嵌入模型与云端依赖
- 单静态二进制，支持 Homebrew、预编译包与源码构建

## 适用场景

- 让编码 agent 查询项目所用版本的真实文档
- 避免 agent 因训练数据过时而引用已废弃 API
- 本地索引多个文档站并跨站全文搜索
- 对比文档站两次刷新之间的变更

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L16: Pinax is a small Go CLI that crawls a public documentation site, indexes its
> L17: text, and exposes it to any Model Context Protocol
> L112: `pinax init` connects Claude Code, Cursor and OpenCode for one project. To

## 星数曲线

```mermaid
xychart-beta
    title "DesmondSanctity/pinax 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-23", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-01 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ef1fd63129e5` · [字段定义](../../DATASET.md)*
