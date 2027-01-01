# th3nolo/openrouter-mcp

⭐ 13 · TypeScript · MIT · 推送 2026-10-31 · [GitHub](https://github.com/th3nolo/openrouter-mcp) · [官网](https://th3nolo.com/articles/openrouter-stateless-mcp-2026-07-28) · 个人维护

**面向 Claude Code 等 MCP 客户端的 OpenRouter 无状态服务与 CLI**

提供两个入口接入 OpenRouter：无状态 MCP 服务器（13 个工具、1 个资源，支持 stdio 与本地 HTTP 传输）和同名 CLI。工具覆盖模型目录检索、供应商与排行查询、账户额度与活动分析，以及 chat_with_model/compare_models 生成调用；CLI 在管道输出时自动切换 JSON。要求 Node.js 24 LTS 与 pnpm 12.0.0（固定版本，npm 不可用），需 OpenRouter API key，管理类操作另需 management key；HTTP 模式仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 MCP 工具与 1 个 API-key 用量资源，支持 stdio 和本地 HTTP 传输
- CLI 与服务器共享同一操作层，管道输出自动转 JSON
- chat_with_model 与 compare_models 生成并返回 generation_id 以查询 token/延迟/成本
- 仅支持 MCP 2026-07-28 规范，每个 HTTP POST 独立无会话

## 适用场景

- 让 Claude Code 或其他 MCP 客户端调用 OpenRouter 上的模型
- 在命令行检索模型目录、供应商与排行数据
- 查询 OpenRouter 账户额度、活动与分析数据

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # OpenRouter MCP server
> L3: This project connects agents to OpenRouter through two front doors: an agent-first command-line interface and a stri
> L82: `stdio` is the default transport for local Claude integrations.

## 星数曲线

```mermaid
xychart-beta
    title "th3nolo/openrouter-mcp 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-21", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [14, 13, 13]
```

2026-12-03 14 → 2027-01-01 13（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `7cdf20f5f026` · [字段定义](../../DATASET.md)*
