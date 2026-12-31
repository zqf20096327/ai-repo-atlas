# hanzoai/python-sdk

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/hanzoai/python-sdk) · [官网](https://hanzo.ai) · 组织维护

**面向开发者的 Hanzo API Python 客户端与配套工具包**

从 Hanzo API OpenAPI 文档生成的 Python 客户端，覆盖全部 /v1 路由，附带手写的高层能力：budget、policy、audit、search、kb、graph 六个模块。认证走 IAM client_credentials 流程，拒绝与人工审批以 Ok/Denied/Held 三态返回。仓库同时发布 hanzo-mcp、hanzo-memory、hanzo-tools、hanzo-train 等多个 PyPI 包。要求 Python 3.12+，导入耗时 15-35 秒，包体积 68 MB。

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

- 由 OpenAPI 文档生成，覆盖全部 /v1 路由
- Ok/Denied/Held 三态应答与 401 一次性重铸令牌
- 同仓库发布 MCP server、内存服务、工具包等多个 PyPI 包
- 支持租户绑定（as_）以受限主体身份调用

## 适用场景

- 在 Python 应用中接入 Hanzo API 的预算、策略与审计能力
- 为多租户产品以客户身份代理调用 Hanzo 服务
- 部署 hanzo-mcp 提供 MCP 工具服务

## 场景标签

 · 领域:AI 基础设施/SDK

## 证据(README 行号)

> L5: `hanzoai` is the Python client for the Hanzo API, generated from the API's own
> L212: |`six`|budget, policy, search, kb, graph and audit in one flow|`/v1/allowance`, `/v1/billing/balance`, `/v1/entitl
> L251: |`hanzo-mcp`|`hanzo_mcp`|3.12+|MCP server, command `hanzo-mcp`|

## 星数曲线

```mermaid
xychart-beta
    title "hanzoai/python-sdk 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a8f1c8dad3fc` · [字段定义](../../DATASET.md)*
