# astaxie/TokenHub

⭐ 1,506 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/astaxie/TokenHub) · [官网](https://thinkinai-labs.github.io/tokenhome/) · 个人维护 · 中文 README

**企业级 AI 模型访问治理网关：路由、权限、成本归因**

TokenHub 是面向企业的 AI Token 治理基础设施，在每次模型调用前加入治理控制层：按场景、成本、健康度做模型路由与回退，按人员/团队/项目分配项目级 API key、配额与并发控制，将用量归因到用户、项目、模型与成本中心，并对账上游服务商账单。支持 OAuth/OIDC 企业登录、RBAC 与审计。提供 OpenAI 兼容与 Anthropic Messages 风格 API。默认 SQLite 私有部署，可选 PostgreSQL 多实例。通过 systemd 原生安装脚本或 Docker Compose 部署，控制台支持英/中/日/俄切换。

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

- 模型路由：按场景、成本、性能、健康度与回退策略选择模型
- 项目级 key 管理：团队归属、成员权限、配额与并发控制
- 用量归因与上游账单对账（provider reconciliation）
- 150+ provider 模板与 OpenAI/Anthropic 兼容 API 端点

## 适用场景

- 企业统一管理各团队对模型服务的访问与配额
- 财务与平台团队核对 AI 实际支出与上游账单
- 私有化部署网关接入 OpenAI、Anthropic、本地模型等上游

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  TokenHub is enterprise Token Governance infrastructure for AI: model routing, access control, token cost optimizati
> L28: The core problem is what happens after every team, application, and workflow starts consuming more models and more 

## 星数曲线

```mermaid
xychart-beta
    title "astaxie/TokenHub 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1462 --> 1510
    line [1466, 1469, 1470, 1469, 1471, 1473, 1476, 1479, 1480, 1483, 1490, 1492, 1493, 1495, 1497, 1499, 1500, 1501, 1504, 1506, 1506]
```

2026-12-04 1,466 → 2027-01-02 1,506（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bd2a8d211b91` · [字段定义](../../DATASET.md)*
