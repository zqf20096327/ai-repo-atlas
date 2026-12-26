# zacharytamas/spindle-runtime

⭐ 3 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/zacharytamas/spindle-runtime) · [官网](https://spindle.tools) · 个人维护

**在 Node/Bun 上运行 Standard Agent 规范项目的自托管运行时**

TypeScript 编写的 Standard Agent Specification 0.2.0 运行时：从 agents/ 目录加载定义，可在本地运行对话、将 agent 暴露为 MCP 工具、通过 HTTP/WebSocket 提供基于 SQLite 的持久线程服务。支持通过 config.toml 配置 provider 连接与路由、注册 agent 工具别名并跨项目调用，无模型 key 时可用脚本化响应运行。需 Node 22.19+ 与 pnpm 构建，服务端为纯 HTTP，TLS 需外置反代。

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

- 在 Node 与 Bun 上运行 Standard Agent Specification 0.2.0 项目
- SQLite 持久线程，HTTP/WebSocket 服务与 API key 鉴权
- 将本地 agent 注册为 MCP 工具，供 Codex 与 Claude Code 调用
- provider 连接路由与 validate --routes 检查

## 适用场景

- 自托管运行遵循 Standard Agent 规范的 agent 项目
- 把多个 agent 作为 MCP 工具接入 Codex/Claude Code 等客户端
- 通过 HTTP/WebSocket 提供持久化多轮对话服务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Spindle runs Standard Agent Specification 0.2.0 projects on Node and Bun. Load definitions from an `agents/` directo
> L145: Register your agents once, then have your client launch `spindle mcp` over stdio. Each alias appears as a separate

## 星数曲线

```mermaid
xychart-beta
    title "zacharytamas/spindle-runtime 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c363a8f78f1f` · [字段定义](../../DATASET.md)*
