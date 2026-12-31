# t8y2/dbx

⭐ 35,285 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/t8y2/dbx) · [官网](https://dbxio.com) · 组织维护 · 中文 README

**给开发者的轻量数据库管理工具，内置 AI 助手生成 SQL**

单文件约 25 MB 的跨平台数据库客户端，声称支持 100+ 数据库（MySQL、PostgreSQL、SQLite、Redis、MongoDB、达梦等），无 JRE/Python/Chromium 依赖。核心机制包括查询编辑器（自动补全、格式化）、数据网格、模式工具（ER 图、模式 diff）、消息队列与中间件控制台、签名沙箱插件系统。AI 部分提供自然语言转 SQL、SQL 解释/优化/纠错，AI 生成的 SQL 经内置安全检查后执行；并作为 MCP Server 供 AI 编码代理查询数据库。提供桌面端、Docker 自托管、Web 与 CLI 形态。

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

- 单文件约 25 MB，无 JRE/Python/Chromium 运行时依赖
- AI SQL 助手：自然语言生成 SQL，带执行前安全检查
- 内置 MCP Server，供 Claude Code/Cursor 等代理查询已有数据库连接
- 插件系统签名验证并沙箱运行，提供 Go/TypeScript SDK

## 适用场景

- 用一个工具管理 100+ 种数据库的日常查询与 schema 变更
- 高亮表结构后用自然语言生成并执行 SQL
- 让 AI 编码代理通过 MCP 复用已配置的数据库连接
- Docker 自托管供团队共用连接与功能

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L133:  🪶 25 MB, zero runtime bloat
> L137:  Highlight a table, describe what you want, get SQL back — no copy-paste between tools. Works with Claude, OpenAI,
> L163: Describe what you want in plain language — get SQL back. DBX can explain queries, optimize SQL, fix errors, and ru

## 星数曲线

```mermaid
xychart-beta
    title "t8y2/dbx 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 31650 --> 35615
    line [31980, 32189, 32326, 32434, 32482, 32528, 32641, 32842, 32979, 33064, 33110, 33161, 33333, 33455, 33766, 33916, 33973, 34036, 34189, 34304, 34409, 34514, 34606, 34658, 34698, 35011, 35285]
```

2026-12-02 31,980 → 2026-12-31 35,285（+3,305）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `d7ce99842dff` · [字段定义](../../DATASET.md)*
