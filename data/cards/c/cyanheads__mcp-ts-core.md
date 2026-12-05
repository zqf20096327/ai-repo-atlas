# cyanheads/mcp-ts-core

⭐ 154 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/cyanheads/mcp-ts-core) · [官网](https://www.npmjs.com/package/@cyanheads/mcp-ts-core) · 个人维护

**给开发者的 TypeScript 框架：构建 MCP 服务器**

基于 TypeScript 的 MCP（Model Context Protocol）服务器开发框架，运行于 Bun、Node.js 24+ 或 Cloudflare Workers。提供 tool/resource/prompt 等 typed 构建器、JWT/OAuth 鉴权、租户级存储、stdio 与 HTTP 传输、结构化日志与可选 OpenTelemetry。每个脚手架附带 Agent Skills 与 CLAUDE.md/AGENTS.md，供 Claude Code、Codex 等 agent 按工作流构建、测试、审查与发布服务器。可选集成 DuckDB、Supabase、OpenTelemetry SDK 以 peer dependency 形式按需安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 tool/resource/prompt/appTool 等 typed 构建器与 createApp() 入口
- 支持 JWT/OAuth 鉴权、租户级存储（in-memory/filesystem/Supabase/Cloudflare D1/KV/R2）
- 附带 Agent Skills 供 agent 构建、测试、审查与发布 MCP 服务器
- 支持 Cloudflare Workers 部署与 SEP-2640 Skills 扩展

## 适用场景

- 用 TypeScript 快速搭建连接内部 API 的 MCP 服务器
- 将数据集或工作流通过 MCP 接入 AI agent
- 在 Cloudflare Workers 上托管 MCP 服务

## 场景标签

 · 领域:LLM 基础设施/MCP 框架

## 证据(README 行号)

> L2:  Agent-native TypeScript framework for building MCP servers.
> L13: Connect an API, a dataset, or a workflow to an AI agent through the Model Context Protocol (MCP). Your project hold
> L15: **Agent-native.** Every scaffold ships the framework reference and a set of Agent Skills: workflows for designing t

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/mcp-ts-core 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-21", "2026-12-02", "2026-12-05"]
    y-axis "stars" 151 --> 156
    line [153, 152, 153, 154, 155, 154, 154]
```

2026-11-02 153 → 2026-12-05 154（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `d1f140624f4c` · [字段定义](../../DATASET.md)*
