# kovrichard/catalyst

⭐ 471 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kovrichard/catalyst) · [官网](https://catalyst.konvert7.com) · 个人维护

**面向开发者的 Agentic Next.js 全栈脚手架**

一个 Next.js 全栈启动模板，预置认证、数据库、支付、邮件、文件存储、日志与 SEO 等模块，并可通过 bun run configure 移除不需要的功能。其 agentic 部分包括：Agent 停止时自动触发九项代码检查并将失败原因回传、AGENTS.md 架构规则转化为构建失败、以及在 /api/mcp 提供只读 MCP 服务器（API key、限流、字段白名单）供外部 Agent 查询数据库。需 Bun 运行时，提供 Docker 部署路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 停止即运行 9 项检查（Biome、tsc、knip、secretlint 等），失败原因回传给 Agent
- 只读 MCP 服务器：API key 认证、每 key 限流、模型/字段白名单、按调用者行级 scoping
- 提供 list_tables/describe_table/query_table/get_record 四个工具，写入被刻意移除
- bun run configure 可干净移除 auth/数据库/邮件/MCP/Redis/存储/Stripe/tRPC

## 适用场景

- 用 AI 编码工具开发 Next.js 产品并希望提交前自动通过代码检查
- 让外部 Agent 通过 MCP 安全地查询应用的数据库
- 快速搭建带认证、支付、存储的 SaaS 起点

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Build your product, not your setup. The Next.js starter where your agent reviews itself and your
> L24: **Agent-ready from day one.** A read-only MCP server at `/api/mcp` with API keys, per-key rate
> L27: **Keep only what you need.** `bun run configure` removes auth, the database, email, MCP, Redis,

## 星数曲线

```mermaid
xychart-beta
    title "kovrichard/catalyst 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-19"]
    y-axis "stars" 469 --> 473
    line [471, 470, 471, 472, 471, 471]
```

2026-11-20 471 → 2026-12-19 471（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fdd20e124379` · [字段定义](../../DATASET.md)*
