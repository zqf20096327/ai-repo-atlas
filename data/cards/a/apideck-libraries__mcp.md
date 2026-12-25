# apideck-libraries/mcp

⭐ 20 · Dockerfile · MIT · 推送 2026-12-20 · [GitHub](https://github.com/apideck-libraries/mcp) · [官网](https://mcp.apideck.dev/mcp) · 组织维护

**让 MCP agent 通过 Apideck 统一 API 访问 200+ 连接器**

Apideck Unified API 的 Model Context Protocol 服务器，支持会计、CRM、HRIS、文件存储、ATS 等 10 个统一 API，暴露 380+ 端点工具与 4 个工作流工具。提供三种模式（dynamic/static/code）控制 token 消耗，支持托管端点（HTTP）与本地 stdio（npx）两种运行方式，凭据可通过 API key 或 Vault 会话 JWT 传递，并支持消费者范围限定与身份锁定。面向需要让 agent 调用 SaaS 集成 API 的开发者。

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

- 覆盖 10 个统一 API、380+ 工具与 4 个工作流工具（如月末结账、账单支付）
- 三种模式（dynamic/static/code）控制暴露的工具与初始 token 量
- 支持托管 HTTP 端点与本地 stdio 运行，凭据支持 API key 与 Vault 会话 JWT
- 支持 consumer 范围限定、身份锁定与删除工具默认隐藏等安全默认值

## 适用场景

- 让 Claude/Agent 通过对话操作会计系统的发票与账单
- 统一接入多个 SaaS（CRM/HRIS/文件存储）而无需逐个开发集成
- 以受限的 JWT 会话让终端用户的 agent 安全调用工具

## 场景标签

 · 领域:API集成/AI agent 基础设施

## 证据(README 行号)

> L9: Model Context Protocol server for the Apideck Unified API. Connect any MCP-compatible agent to 200+ connectors — acc
> L101: **380+ tools** across 10 unified APIs (run `list_tools({})` for live per-domain counts):

## 星数曲线

```mermaid
xychart-beta
    title "apideck-libraries/mcp 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-25"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-11-26 21 → 2026-12-25 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7d1c8a3e6740` · [字段定义](../../DATASET.md)*
