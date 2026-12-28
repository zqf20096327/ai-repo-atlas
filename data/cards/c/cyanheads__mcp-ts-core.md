# cyanheads/mcp-ts-core

⭐ 154 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/cyanheads/mcp-ts-core) · [官网](https://www.npmjs.com/package/@cyanheads/mcp-ts-core) · 个人维护

**用 TypeScript 构建 MCP 服务器的基础设施框架**

面向开发者的 TypeScript 框架，用于构建 MCP（Model Context Protocol）服务器：提供工具/资源/提示词的类型化构建器、JWT/OAuth 鉴权与租户级存储、stdio 与 HTTP 传输、结构化日志与可选 OpenTelemetry、定义 lint 与契约/模糊测试。脚手架附带 Agent Skills（设计工具、写测试、安全审查、发版的工作流），可在 Claude Code/Codex 等 agent 中按技能构建与维护项目。运行于 Bun、Node.js 24+ 或 Cloudflare Workers，通过 bunx init 脚手架或 bun add 引入现有项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化 builder 定义 tool/resource/prompt/MCP Apps，经 createApp() 注册
- JWT/OAuth 鉴权、per-definition scopes、可切换后端的租户级存储
- enrichment/errors 声明式契约：结果富化与带恢复指引的类型化错误
- 定义 lint 在构建期检查 schema、scope、format parity；可选 OpenTelemetry

## 适用场景

- 把团队内部 API 封装成 MCP 工具给 AI agent 调用
- 在 Cloudflare Workers 上托管 MCP 服务
- 通过 Claude Code 等 agent 按内置技能搭建并维护 MCP 服务器

## 场景标签

 · 领域:LLM 基础设施/MCP 开发框架

## 证据(README 行号)

> L2:  Agent-native TypeScript framework for building MCP servers.
> L13: Connect an API, a dataset, or a workflow to an AI agent through the Model Context Protocol (MCP). Your project hold

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/mcp-ts-core 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-28"]
    y-axis "stars" 153 --> 156
    line [155, 154, 154]
```

2026-11-29 155 → 2026-12-28 154（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `86f8e436f62d` · [字段定义](../../DATASET.md)*
