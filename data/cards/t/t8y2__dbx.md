# t8y2/dbx

⭐ 33,333 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/t8y2/dbx) · [官网](https://dbxio.com) · 组织维护 · 中文 README

**轻量跨平台数据库客户端，内置 AI 助手与 MCP**

约 25 MB 单二进制的数据库管理工具，支持 100+ 数据库及 Kafka、Redis 等中间件控制台，提供桌面端（macOS/Windows/Linux）、Docker/Web 自托管与 CLI。AI 部分：自然语言生成/解释/优化 SQL，生成的 SQL 经内置安全检查后执行，可接入 Claude、OpenAI 或 Ollama 本地模型；另提供独立分发的 MCP server，让 Claude Code、Cursor 等 agent 复用 DBX 中配置的连接查询数据库，并支持只读/读写/完全访问三级权限模式。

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

- 支持 100+ 数据库（含达梦、人大金仓等国产库）与消息队列控制台
- 自然语言生成 SQL，执行前经内置安全检查
- 独立 MCP server 支持只读/读写/完全访问三级权限
- 签名沙箱插件系统，提供 Go/TypeScript SDK

## 适用场景

- 用一个工具管理 MySQL、Redis、MongoDB 等多种数据库连接
- 在编辑器里用自然语言生成并执行 SQL
- 让 Claude Code/Cursor 等 AI agent 通过 MCP 查询已有数据库连接
- 团队通过 Docker 自托管共享数据库访问入口

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L112:  No Java JRE. No Python venv. No bundled Chromium. DBX ships as a single small binary — download, install, connect
> L115:  Highlight a table, describe what you want, get SQL back — no copy-paste between tools. Works with Claude, OpenAI,
> L118:  DBX speaks the Model Context Protocol. Claude Code, Cursor, Windsurf, and other AI coding agents can query your d

## 星数曲线

```mermaid
xychart-beta
    title "t8y2/dbx 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 30238 --> 33614
    line [30519, 30629, 30775, 30924, 31055, 31099, 31141, 31226, 31428, 31537, 31711, 31766, 31834, 31980, 32189, 32326, 32434, 32482, 32528, 32641, 32842, 32979, 33064, 33110, 33161, 33333]
```

2026-11-17 30,519 → 2026-12-16 33,333（+2,814）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fab925012f79` · [字段定义](../../DATASET.md)*
