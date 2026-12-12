# t8y2/dbx

⭐ 33,064 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/t8y2/dbx) · [官网](https://dbxio.com) · 个人维护 · 中文 README

**面向开发者/DBA的轻量级跨平台数据库管理客户端**

用 Rust 构建的数据库客户端，单个约 25 MB 二进制，无需 JRE/Python/Chromium，支持 100+ 数据库与 Kafka、Redis 等消息队列和中间件控制台。功能覆盖 SQL 编辑器、数据表格、模式工具、数据导入导出、SSH 隧道与插件商店。AI 部分包括自然语言生成 SQL 的内置助手（配合 Claude、OpenAI 或本地模型）和独立分发的 MCP Server，允许 AI 编码代理通过已配置连接查询数据库。桌面端外另有 Web、Docker 与 CLI 形态。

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

- 支持 100+ 数据库与消息队列/中间件控制台
- 内置 AI SQL 助手，带生成 SQL 运行前的安全检查
- 独立分发的 MCP Server，供 AI 代理查询数据库（read_only/safe_write/high_risk_write 三档权限）
- 单二进制约 25 MB，提供桌面、Web、Docker、CLI 多形态

## 适用场景

- 用一个工具管理多种关系型/NoSQL 数据库连接
- 通过自然语言生成并执行 SQL 查询
- 让 Claude Code/Cursor 等 AI 代理读取自有数据库
- 团队通过 Docker 自托管共享数据库访问

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: 100+ databases in 25 MB. Desktop, Docker, CLI, built-in AI assistant, and MCP Server.
> L105:  No Java JRE. No Python venv. No bundled Chromium. DBX ships as a single small binary — download, install, connect
> L108:  Highlight a table, describe what you want, get SQL back — no copy-paste between tools. Works with Claude, OpenAI,

## 星数曲线

```mermaid
xychart-beta
    title "t8y2/dbx 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 30038 --> 33246
    line [30305, 30339, 30381, 30519, 30629, 30775, 30924, 31055, 31099, 31141, 31226, 31428, 31537, 31711, 31766, 31834, 31980, 32189, 32326, 32434, 32482, 32528, 32641, 32842, 32979]
```

2026-11-13 30,305 → 2026-12-12 32,979（+2,674）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b0ae3cc49d04` · [字段定义](../../DATASET.md)*
