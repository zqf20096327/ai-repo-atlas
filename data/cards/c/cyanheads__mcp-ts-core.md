# cyanheads/mcp-ts-core

⭐ 154 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/cyanheads/mcp-ts-core) · [官网](https://www.npmjs.com/package/@cyanheads/mcp-ts-core) · 个人维护

**面向开发者的 TypeScript MCP 服务器构建框架**

用于构建 Model Context Protocol 服务器的 TypeScript 框架：提供 tool/resource/prompt 等类型化构建器、createApp 入口、JWT/OAuth 鉴权、多种可切换存储后端、结构化日志与可选 OpenTelemetry。采用 agent-native 工作流：脚手架附带 Agent Skills（设计工具、测试、安全审查、发布），开发者可在 Claude Code/Codex 等 agent 中按技能驱动开发。运行于 Bun、Node.js 24+ 或 Cloudflare Workers，支持 stdio 与 HTTP 传输。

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

- 提供 tool/resource/prompt/MCP Apps 的类型化构建器与 createApp 入口
- enrichment/errors 声明式契约，经 tools/list 对客户端可见并有 lint 校验
- 支持 stdio 与 HTTP 传输，可部署于 Bun/Node.js 24+/Cloudflare Workers
- 脚手架内置 Agent Skills 工作流与 CLAUDE.md/AGENTS.md

## 适用场景

- 将团队内部 API 封装为 MCP 工具供 AI agent 调用
- 构建需要鉴权、租户隔离存储的 MCP 服务器
- 在 Cloudflare Workers 上托管 MCP 服务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L2:  Agent-native TypeScript framework for building MCP servers.
> L13: Connect an API, a dataset, or a workflow to an AI agent through the Model Context Protocol (MCP). Your project hold
> L15: **Agent-native.** Every scaffold ships the framework reference and a set of Agent Skills: workflows for designing t

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/mcp-ts-core 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-12-02", "2026-12-17"]
    y-axis "stars" 153 --> 156
    line [154, 155, 154, 154]
```

2026-11-18 154 → 2026-12-17 154（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `70ef5382faba` · [字段定义](../../DATASET.md)*
