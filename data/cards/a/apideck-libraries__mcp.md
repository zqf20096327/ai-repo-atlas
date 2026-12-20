# apideck-libraries/mcp

⭐ 20 · Dockerfile · MIT · 推送 2026-12-17 · [GitHub](https://github.com/apideck-libraries/mcp) · [官网](https://mcp.apideck.dev/mcp) · 组织维护

**将 Apideck 统一 API 接入 MCP agent 的服务器**

面向 Apideck 统一 API 的 Model Context Protocol 服务器：让任何 MCP 兼容 agent 通过一次集成访问 200+ 连接器，覆盖会计、CRM、文件存储、HRIS、ATS、电商等 10 个统一 API，暴露 380+ 端点工具与 4 个工作流工具。支持三种模式（dynamic/static/code）控制 token 消耗，提供托管端点与本地 stdio 两种运行方式，内置身份锁定、consumer 作用域、scope 过滤与 JWT 会话令牌等访问控制机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 380+ 工具覆盖 10 个统一 API 与 200+ 连接器
- 三种模式（dynamic/static/code）控制工具暴露与 token 开销
- 4 个工作流工具将多调用编排为单一 MCP 工具
- 支持托管 HTTP 端点与本地 stdio（npx）两种运行方式

## 适用场景

- 让 Claude/Cursor 等 MCP agent 查询和操作会计、CRM、HRIS 系统数据
- 通过 Vault 会话令牌让终端用户的 agent 安全调用工具
- 以月结工作流工具批量拉取应收/应付/资产负债/损益报表

## 场景标签

 · 领域:API 集成/LLM 基础设施

## 证据(README 行号)

> L9: Model Context Protocol server for the Apideck Unified API. Connect any MCP-compatible agent to 200+ connectors — acc
> L101: **380+ tools** across 10 unified APIs (run `list_tools({})` for live per-domain counts):
> L128: ## Hosted

## 星数曲线

```mermaid
xychart-beta
    title "apideck-libraries/mcp 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-12-20"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-11-21 21 → 2026-12-20 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `85f63c454ceb` · [字段定义](../../DATASET.md)*
