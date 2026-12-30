# brtydse100/litegate

⭐ 15 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/brtydse100/litegate) · [官网](https://brtydse100.github.io/litegate/) · 个人维护

**面向用户的 LiteLLM 密钥自助管理门户与 API**

LiteGate 提供一个自助门户与自动化 API，让普通用户无需 LiteLLM 管理面板即可创建和管理自己的受治理 LiteLLM API key，管理员无需分发 master key。支持 SSO（OIDC）或本地账号登录，展示可用模型、预算、花费与限速，SSO 组可自动映射到 LiteLLM 团队以继承预算与模型策略；另含本地用户管理、团队策略、管理员批量编辑、审计历史、指标与备份/恢复工具。定位为 LiteLLM 之上的访问层，非替代品。前端 React、后端 FastAPI，通过 Docker Compose 或 Kubernetes/Helm 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用户一键创建个人 key，无需管理员面板与 master key
- SSO 组自动映射 LiteLLM 团队，继承预算与模型策略
- 管理员批量编辑、自动化 API、审计历史与备份/恢复工具
- OIDC 令牌签名验证、HttpOnly 会话、PBKDF2 密码哈希等安全机制

## 适用场景

- 给团队成员自助发放和管理受预算限制的 LLM API key
- 通过 SSO 分组自动套用已有的团队预算与模型策略
- 用自动化 API 让 agent 以 management key 批量管理密钥

## 场景标签

 · 领域:LLM 基础设施/密钥与访问管理

## 证据(README 行号)

> L3: LiteGate - secure, managed access to AI API keys
> L59: LiteGate is an access layer, not a LiteLLM replacement. LiteLLM remains
> L64: Requirements: Docker with Compose, a reachable LiteLLM instance, and its master

## 星数曲线

```mermaid
xychart-beta
    title "brtydse100/litegate 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-30"]
    y-axis "stars" 10 --> 16
    line [11, 13, 14, 15, 15]
```

2026-12-01 11 → 2026-12-30 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dc6113fc08bb` · [字段定义](../../DATASET.md)*
