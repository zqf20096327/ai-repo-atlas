# intelligo-dev/intelligo

⭐ 433 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/intelligo-dev/intelligo) · [官网](https://intelligo.dev) · 组织维护

**为垂直 AI SaaS 提供认证/工作区/计费/额度/审计的应用框架**

面向构建垂直 AI SaaS 的应用框架：把模型之外的部分——认证与多租户工作区、计划与功能门控、额度预留与按用量结算、Stripe 计费、审计事件、Postgres 任务队列——做成可升级的 npm 包，以 Next.js 应用形式部署。Agent 部分由开发者自带框架（如 Vercel AI SDK、Mastra），Intelligo 只在执行两侧做准入（额度持有、计划校验）与结算（CAS 防重复计费）。页面以 shadcn registry block 形式安装为源码，变体隔离在配置与多语言消息文件中。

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

- 执行边界机制：begin→你的框架→complete/settle，最坏成本预持有、CAS 结算防重复计费
- 模型 id 作为带单价的 registry key，未注册价格在准入时拒绝并触发架构测试
- 认证、计费、审计、任务队列等 11 个 npm 包，单一 PostgreSQL（pgvector），无 Redis
- 页面以 shadcn registry block 安装为源码，配置文件保留自定义变体

## 适用场景

- 从零搭建面向特定行业的 AI SaaS，复用租户与计费层
- 自带 agent 框架，只需补齐额度控制与按 token 计费
- 需要审计记录每次 AI 运行的成本与拒绝原因

## 场景标签

 · 领域:AI 应用开发框架/SaaS 基础设施

## 证据(README 行号)

> L3: **The application framework for vertical AI SaaS.**
> L36: Intelligo ships the second half finished and stays out of the first. There is no `IntelligoAgent`, no wrapper aroun
> L53: It is **not** an AI framework or a wrapper over one, not a component library, not a hosted platform — you deploy it

## 星数曲线

```mermaid
xychart-beta
    title "intelligo-dev/intelligo 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-11", "2026-12-05"]
    y-axis "stars" 430 --> 434
    line [431, 432, 433, 433]
```

2026-11-02 431 → 2026-12-05 433（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `869e06c83b1c` · [字段定义](../../DATASET.md)*
