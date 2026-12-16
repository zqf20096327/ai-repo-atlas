# astaxie/TokenHub

⭐ 1,480 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/astaxie/TokenHub) · [官网](https://thinkinai-labs.github.io/tokenhome/) · 个人维护 · 中文 README

**企业 AI 模型访问治理网关：路由、权限、成本归因与账单对账**

TokenHub 为企业提供 AI 模型生命周期治理层，覆盖上游接入、项目密钥、路由策略、用量归因、预算控制与账单对账。核心机制包括按用户/项目/团队的密钥与配额管理、带优先级/权重/故障转移的路由策略、按团队角色的三个工作区（用户/组长/管理员）、OAuth/OIDC 企业登录与 RBAC 审计。API 层提供 OpenAI 兼容端点及 Anthropic Messages 协议。默认 SQLite 私有部署，支持 PostgreSQL 多实例水平扩展，提供 systemd 原生安装与 Docker Compose 部署，控制台支持四种界面语言。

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

- OpenAI 兼容 API 与 Anthropic Messages 协议端点（chat/embeddings/rerank/images）
- 原生 Provider 适配器覆盖 OpenAI、Azure OpenAI、Anthropic、Gemini、DeepSeek、Qwen 等，另有 150+ 模板
- 用户/组长/管理员三角色工作区与 OAuth/OIDC、RBAC、审计
- SQLite 单机部署与 PostgreSQL 多实例扩展，systemd/Docker Compose 双安装方式

## 适用场景

- 企业统一管理多团队多项目的模型密钥与配额
- 按场景/成本/健康度配置模型路由与故障转移策略
- 将内部用量与上游账单对账并做成本归因
- 私有化部署一套企业级模型访问网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  TokenHub is enterprise Token Governance infrastructure for AI: model routing, access control, token cost optimizati
> L37: Many open source AI gateways focus on provider fan-out: one endpoint that can call many upstreams. That helps devel
> L65: - OpenAI-compatible model APIs: `/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`; Anthropic Messages APIs:

## 星数曲线

```mermaid
xychart-beta
    title "astaxie/TokenHub 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1444 --> 1483
    line [1447, 1448, 1450, 1449, 1450, 1449, 1451, 1453, 1454, 1459, 1462, 1464, 1466, 1469, 1470, 1469, 1471, 1473, 1476, 1479, 1480]
```

2026-11-17 1,447 → 2026-12-16 1,480（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `cead1054963d` · [字段定义](../../DATASET.md)*
