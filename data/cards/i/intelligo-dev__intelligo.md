# intelligo-dev/intelligo

⭐ 437 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/intelligo-dev/intelligo) · [官网](https://intelligo.dev) · 组织维护

**垂直 AI SaaS 应用框架：提供 auth/租户/计费/积分/执行边界等外围设施**

面向构建垂直领域 AI SaaS 的 TypeScript 应用框架，基于 Next.js 与 PostgreSQL。定位为 Agent 之外的那一半：多租户工作区、认证与 OAuth、计划与功能门控、积分余额与预留、按 token 计价与结算、Stripe 订阅、审计事件、Postgres 任务队列（无 Redis）、管理控制台。不提供 Agent 抽象，模型调用由开发者使用自己的框架完成，框架只在执行边界两侧做准入、结算与记录。页面以 shadcn registry 区块形式安装为源码，npm 包可独立升级，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- executions 执行边界：准入（成本预留）→ 运行（开发者框架）→ 结算（CAS 防重复计费）
- 模型 id 作为带单价的 registry key，未注册价格的 id 在准入时被拒绝
- 页面以 shadcn registry 区块安装为源码，配置与文案隔离以支持再安装
- 单一 PostgreSQL 含 pgvector，无 Redis、无独立向量库

## 适用场景

- 自建垂直 AI SaaS 时复用租户、计费、积分与审计等公共设施
- 为自有 Agent 框架的运行接入成本计量、额度控制与按请求记录
- 搭建需要按计划做功能门控与配额限制的 AI 产品

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **The application framework for vertical AI SaaS.**
> L36: Intelligo ships the second half finished and stays out of the first. There is no `IntelligoAgent`, no wrapper aroun
> L53: It is **not** an AI framework or a wrapper over one, not a component library, not a hosted platform — you deploy it

## 星数曲线

```mermaid
xychart-beta
    title "intelligo-dev/intelligo 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 432 --> 438
    line [433, 434, 435, 436, 437, 437]
```

2026-11-25 433 → 2026-12-24 437（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `687cc4349ccf` · [字段定义](../../DATASET.md)*
