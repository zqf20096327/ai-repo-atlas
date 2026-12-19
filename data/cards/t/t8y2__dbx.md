# t8y2/dbx

⭐ 33,973 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/t8y2/dbx) · [官网](https://dbxio.com) · 个人维护 · 中文 README

**面向开发者的轻量跨平台数据库客户端，内置 AI 助手与 MCP**

单文件约 25 MB 的跨平台数据库管理工具，覆盖 100+ 数据库与消息队列/中间件控制台，提供桌面端、Docker、Web 与 CLI 形态。SQL 编辑器、数据表格、Schema 工具、数据导入导出与迁移之外，内置 AI SQL 助手（自然语言生成 SQL、解释、纠错，运行前经安全检查），并提供独立分发的 MCP Server，使 Claude Code、Cursor 等 AI agent 通过已有连接查询数据库。支持 SSH 隧道、加密配置导出、签名沙箱插件体系与 Go/TypeScript SDK。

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

- 100+ 数据库驱动（含达梦、人大金仓等），单文件约 25 MB，无捆绑 Chromium/JRE
- AI SQL 助手：自然语言生成/解释/优化 SQL，运行前内置安全检查，支持 Claude、OpenAI、本地模型
- 独立 Rust MCP Server，让 AI coding agent 复用 DBX 已配置的连接
- Kafka/RocketMQ/RabbitMQ/Pulsar/MQTT 等中间件控制台与签名沙箱插件商店

## 适用场景

- 用一个工具连接和管理 MySQL、Redis、MongoDB 等多种数据库
- 用自然语言描述需求生成并执行 SQL
- 让 Claude Code / Cursor 通过 MCP 查询我的数据库
- 通过 Docker 自部署给团队统一访问数据库

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L129:  Highlight a table, describe what you want, get SQL back — no copy-paste between tools. Works with Claude, OpenAI,
> L131:  🔌 MCP: your databases, AI-ready
> L155: Describe what you want in plain language — get SQL back. DBX can explain queries, optimize SQL, fix errors, and ru

## 星数曲线

```mermaid
xychart-beta
    title "t8y2/dbx 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 30625 --> 34215
    line [30924, 31055, 31099, 31141, 31226, 31428, 31537, 31711, 31766, 31834, 31980, 32189, 32326, 32434, 32482, 32528, 32641, 32842, 32979, 33064, 33110, 33161, 33333, 33455, 33766, 33916]
```

2026-11-20 30,924 → 2026-12-19 33,916（+2,992）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `81cd07186152` · [字段定义](../../DATASET.md)*
