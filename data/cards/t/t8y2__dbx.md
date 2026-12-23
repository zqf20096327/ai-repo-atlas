# t8y2/dbx

⭐ 34,304 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/t8y2/dbx) · [官网](https://dbxio.com) · 个人维护 · 中文 README

**为开发者提供支持 100+ 数据库的轻量客户端，内置 AI 助手**

单二进制约 25 MB 的跨平台数据库管理工具，原生支持 MySQL、PostgreSQL、Redis、达梦等 100+ 数据库，另有基于 Agent 的 JDBC 扩展连接。提供桌面端（macOS/Windows/Linux）、Docker 自托管与 CLI 三种运行形态，附带消息队列与中间件控制台、签名沙箱插件商店、SSH 隧道与连接加密导入导出。AI 部分：自然语言生成 SQL、查询解释与优化，生成 SQL 经内置安全检查后执行；并通过 MCP Server 将已配置的数据库连接暴露给 AI 编码代理。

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

- 单二进制约 25 MB，无 JRE/venv/Chromium 运行时依赖
- AI SQL 助手支持 Claude、OpenAI、本地模型及 OpenAI 兼容端点，生成 SQL 经安全检查
- MCP Server 使 Claude Code、Cursor、Windsurf 等代理可查询已配置数据库
- 签名沙箱插件系统，提供 Go/TypeScript SDK

## 适用场景

- 用一个工具连接和管理多种数据库与消息队列
- 用自然语言描述需求生成并执行 SQL
- 自托管 Docker 版供团队统一访问数据库
- 让 AI 编码代理通过 MCP 查询现有数据库连接

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L137:  🤖 AI that lives in your editor
> L141:  DBX speaks the Model Context Protocol. Claude Code, Cursor, Windsurf, and other AI coding agents can query your d
> L164: Describe what you want in plain language — get SQL back. DBX can explain queries, optimize SQL, fix errors, and ru

## 星数曲线

```mermaid
xychart-beta
    title "t8y2/dbx 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 30825 --> 34620
    line [31141, 31226, 31428, 31537, 31711, 31766, 31834, 31980, 32189, 32326, 32434, 32482, 32528, 32641, 32842, 32979, 33064, 33110, 33161, 33333, 33455, 33766, 33916, 33973, 34036, 34189, 34304]
```

2026-11-24 31,141 → 2026-12-23 34,304（+3,163）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ee33b6a2e9db` · [字段定义](../../DATASET.md)*
