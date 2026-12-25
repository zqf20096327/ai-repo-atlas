# fastn-ai/fastn-mcp

⭐ 23 · MIT · 推送 2026-11-03 · [GitHub](https://github.com/fastn-ai/fastn-mcp) · [官网](https://fastn.ai) · 组织维护

**托管 MCP 网关：为 AI agent 提供受治理的工具接入端点**

Fastn Connect 的托管 MCP 网关：将多个 MCP server、应用连接器与数据库汇聚到单一 URL，提供 per-user OAuth、RBAC/ABAC 治理、PII/PHI 脱敏、审计日志与 per-tool 配置，供 MCP 客户端以 Streamable HTTP 远程接入。仓库本身不含服务端代码，使用流程为在 connect.fastn.dev 登录并连接工具，复制网关 URL 加入客户端。支持多租户 agent 场景，可通过 access key 以 bearer token 接入无法弹窗登录的客户端。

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

- 单一托管端点聚合多个 MCP server、连接器与数据库
- per-user OAuth、RBAC/ABAC、PII/PHI 脱敏与审计日志
- 支持多租户 agent（一个 agent key 服务多租户与用户）
- 支持 access key bearer token 方式接入

## 适用场景

- 让 AI agent 以受治理方式访问企业 SaaS 工具
- 为多租户 agent 产品提供统一的工具接入网关
- 为无法交互登录的客户端配置 access key 接入

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Fastn MCP Gateway
> L3: One hosted MCP endpoint for all your tools. Fastn Connect puts any number of MCP servers, app connectors and databas
> L5: There is nothing to install or host. This repository holds no server code: it points to the gateway and its docs.

## 星数曲线

```mermaid
xychart-beta
    title "fastn-ai/fastn-mcp 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b11f2f5eb0c1` · [字段定义](../../DATASET.md)*
