# t8y2/dbx

⭐ 33,455 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/t8y2/dbx) · [官网](https://dbxio.com) · 个人维护 · 中文 README

**面向开发者的轻量级跨平台数据库管理客户端，内置 AI 与 MCP**

DBX 是一个约 25 MB 的单二进制跨平台数据库客户端，支持 100+ 数据库（MySQL、PostgreSQL、SQLite、Redis、MongoDB、达梦等）及 Kafka、RocketMQ 等消息队列与中间件控制台。提供桌面端（macOS/Windows/Linux）、Docker/Web 与 CLI 三种形态。AI 部分包括：自然语言生成 SQL、查询解释与优化、SQL 安全检查，以及独立的 Rust MCP Server 供 Claude Code、Cursor 等 AI 编码代理通过已配置连接查询数据库，并支持连接白名单与只读/读写权限模式。插件商店可扩展 S3、Kubernetes、LDAP 等能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,364 位贡献者
- 涨星:近 1 天 **+123**(自 20261016 起算)
- 安装:npm 包 `@dbx-app/mcp-server` 月下载 45,076
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 单二进制约 25 MB，无 JRE/Python/Chromium 依赖
- 内置 AI SQL 助手：自然语言生成 SQL、解释、优化与运行前安全检查
- 独立分发的 Rust MCP Server，供 AI 编码代理查询数据库，带权限模式控制
- 覆盖 100+ 数据库与消息队列/中间件控制台，支持插件扩展

## 适用场景

- 用一个工具连接和管理多种数据库与消息队列
- 用自然语言生成并执行 SQL，由内置安全检查把关
- 让 Claude Code/Cursor 等 AI 代理通过 MCP 访问已配置的数据库连接
- Docker 自托管为团队提供 Web 数据库访问

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L111:  🪶 25 MB, zero runtime bloat
> L117:  🔌 MCP: your databases, AI-ready
> L195: DBX provides a separate Rust-powered MCP server that lets AI coding agents query databases using connections confi

## 星数曲线

```mermaid
xychart-beta
    title "t8y2/dbx 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 30347 --> 33737
    line [30629, 30775, 30924, 31055, 31099, 31141, 31226, 31428, 31537, 31711, 31766, 31834, 31980, 32189, 32326, 32434, 32482, 32528, 32641, 32842, 32979, 33064, 33110, 33161, 33333, 33455]
```

2026-11-18 30,629 → 2026-12-17 33,455（+2,826）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d3ce6b50566b` · [字段定义](../../DATASET.md)*
