# mcp-use/mcp-use-cli

⭐ 53 · TypeScript · 推送 2026-12-03 · [GitHub](https://github.com/mcp-use/mcp-use-cli) · [官网](https://github.com/mcp-use/mcp-use/tree/main/libraries/typescript/packages/cli) · 组织维护

**mcp-use 框架的 CLI：开发服务器与 MCP 客户端工具**

mcp-use monorepo 中 @mcp-use/cli 包的只读镜像，提供预构建 CLI、开发服务器、构建流水线与 MCP 客户端。mcp-use dev 启动开发服务器并提供 MCP 端点、视图 HMR 与 Inspector 挂载，支持 --tunnel 通过中继暴露服务；mcp-use client 可连接 MCP 服务器并列出/调用工具。另提供反馈提交（发送至 PostHog）、基于 ClickHouse 只读 SQL 的服务器分析查询、匿名使用遥测（可用环境变量关闭）。问题与 PR 需提交至 monorepo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npx mcp-use dev 提供 MCP 端点、HMR 与 Inspector
- mcp-use client 连接 MCP 服务器并调用工具
- 基于 ClickHouse 的只读分析查询与 analytics catalog
- 匿名遥测可用 MCP_USE_ANONYMIZED_TELEMETRY/DO_NOT_TRACK 关闭

## 适用场景

- 本地开发与调试 mcp-use 应用的 MCP 端点
- 通过命令行客户端连接并测试 MCP 服务器工具
- 查询 MCP 服务器的使用分析数据

## 场景标签

 · 领域:开发者工具/MCP 基础设施

## 证据(README 行号)

> L11: Prebuilt CLI, development server, build pipeline, and MCP client for
> L29: `mcp-use dev` serves the MCP endpoint, watches views for HMR, and mounts the

## 星数曲线

```mermaid
xychart-beta
    title "mcp-use/mcp-use-cli 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-15", "2026-12-04"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-11-01 52 → 2026-12-04 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `655864ebb182` · [字段定义](../../DATASET.md)*
