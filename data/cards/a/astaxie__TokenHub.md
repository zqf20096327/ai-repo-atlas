# astaxie/TokenHub

⭐ 1,492 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/astaxie/TokenHub) · [官网](https://thinkinai-labs.github.io/tokenhome/) · 个人维护 · 中文 README

**给企业提供 AI 模型统一接入与治理的私有网关**

面向企业的 Token 治理基础设施：在每次模型调用前施加治理控制，覆盖模型路由（按场景、成本、健康与回退策略选模型）、按人/团队/项目分配的权限与配额、用量归因分析，以及内部用量与供应商账单的对账。提供 OpenAI 兼容 API 与 Anthropic Messages API，含用户/团队负责人/管理员三种角色工作区。默认 SQLite 私有部署，提供原生 systemd 安装脚本与 Docker Compose 两种部署方式。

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

- 项目级密钥管理：团队归属、成员权限、配额与并发控制
- 模型路由策略：优先级、权重、故障转移顺序与健康诊断
- 用量按用户/项目/团队/模型/成本中心归因，并与供应商账单对账
- 内置 OpenAI、Azure OpenAI、Anthropic、Gemini、DeepSeek、Qwen 等原生适配器及 150+ 供应商模板

## 适用场景

- 统一管理企业内多个团队对各类模型服务的接入与用量
- 财务与平台团队核对内部 AI 用量与供应商账单差异
- 管理员通过策略调整路由与回退而无需改客户端代码
- 私有化部署一套 OpenAI 兼容的模型访问网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  TokenHub is enterprise Token Governance infrastructure for AI: model routing, access control, token cost optimizati
> L37: Many open source AI gateways focus on provider fan-out: one endpoint that can call many upstreams. That helps devel
> L65: - OpenAI-compatible model APIs: `/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`; Anthropic Messages APIs:

## 星数曲线

```mermaid
xychart-beta
    title "astaxie/TokenHub 星数(近 22 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1445 --> 1496
    line [1449, 1450, 1449, 1451, 1453, 1454, 1459, 1462, 1464, 1466, 1469, 1470, 1469, 1471, 1473, 1476, 1479, 1480, 1483, 1490, 1492, 1492]
```

2026-11-21 1,449 → 2026-12-20 1,492（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a6a409590546` · [字段定义](../../DATASET.md)*
