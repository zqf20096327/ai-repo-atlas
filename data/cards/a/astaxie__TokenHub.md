# astaxie/TokenHub

⭐ 1,492 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/astaxie/TokenHub) · [官网](https://thinkinai-labs.github.io/tokenhome/) · 个人维护 · 中文 README

**企业 AI 网关：统一模型访问与令牌治理**

面向企业的 AI 模型治理网关，覆盖模型接入到用量归因的完整生命周期：按场景/成本/健康度做模型路由与故障回退，按人/团队/项目分配令牌权限与配额，通过缓存与模型选择降低支出，并将内部用量与上游账单对账。提供用户/团队长/管理员三角色工作区，支持 OAuth/OIDC 登录、RBAC 与审计。提供 OpenAI 兼容 API 与原生 systemd、Docker Compose 部署，默认 SQLite，多实例可换 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型路由：按场景、成本、性能、健康与回退策略选模型
- 按项目/团队的项目级密钥、配额与并发控制
- 内部用量与上游账单对账，成本按用户/项目/模型归因
- OpenAI 兼容 API 与 Anthropic Messages API，150+ 供应商模板

## 适用场景

- 统一管理企业内多个上游模型通道与访问权限
- 按团队和项目分配令牌预算并追踪成本
- 对账内部用量与供应商账单
- 无需改客户端代码即可调整路由与回退策略

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  TokenHub is enterprise Token Governance infrastructure for AI: model routing, access control, token cost optimizati
> L26: TokenHub gives enterprises a governance layer for the AI model lifecycle, from provider access and project keys to 
> L65: - OpenAI-compatible model APIs: `/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`; Anthropic Messages APIs:

## 星数曲线

```mermaid
xychart-beta
    title "astaxie/TokenHub 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1445 --> 1496
    line [1450, 1449, 1450, 1449, 1451, 1453, 1454, 1459, 1462, 1464, 1466, 1469, 1470, 1469, 1471, 1473, 1476, 1479, 1480, 1483, 1490, 1492]
```

2026-11-20 1,450 → 2026-12-19 1,492（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4cfc5994672b` · [字段定义](../../DATASET.md)*
