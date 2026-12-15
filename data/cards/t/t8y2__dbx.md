# t8y2/dbx

⭐ 33,161 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/t8y2/dbx) · [官网](https://dbxio.com) · 个人维护 · 中文 README

**面向开发者/DBA 的轻量跨平台数据库客户端，内置 AI 助手**

用 Rust 构建的开源数据库管理工具，单一约 25 MB 二进制文件支持 100+ 数据库及消息队列/中间件控制台，桌面端覆盖 macOS/Windows/Linux，另提供 Docker/Web 部署与 CLI。内置 AI SQL 助手可将自然语言转为 SQL、解释查询、优化与纠错，运行前经安全检查；附带独立 MCP Server，使 Claude Code、Cursor 等 AI agent 通过已配置连接查询数据库，并提供只读/读写/完全访问三级权限模式。支持从 DBeaver/Navicat 导入连接配置。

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

- 单一 ~25 MB 二进制，无 JRE/Python/Chromium 依赖
- AI SQL 助手支持自然语言转 SQL，运行前安全检查
- 独立 MCP Server，可配置 read_only/safe_write/high_risk_write 三级权限
- 插件商店签名+沙箱机制，Go/TypeScript SDK 可自建插件

## 适用场景

- 用一款工具连接管理 MySQL、Redis、MongoDB、达梦等 100+ 数据库
- 自然语言描述需求直接生成并执行 SQL
- 让 Claude Code/Cursor 等 agent 安全访问团队数据库
- Docker 自托管给团队提供浏览器端访问

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L114:  🤖 AI that lives in your editor
> L118:  DBX speaks the Model Context Protocol. Claude Code, Cursor, Windsurf, and other AI coding agents can query your d
> L131: ### 100+ Databases, One Tool

## 星数曲线

```mermaid
xychart-beta
    title "t8y2/dbx 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 30255 --> 33425
    line [30519, 30629, 30775, 30924, 31055, 31099, 31141, 31226, 31428, 31537, 31711, 31766, 31834, 31980, 32189, 32326, 32434, 32482, 32528, 32641, 32842, 32979, 33064, 33110, 33161]
```

2026-11-16 30,519 → 2026-12-15 33,161（+2,642）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `acc48b260666` · [字段定义](../../DATASET.md)*
