# ClawixAI/clawix

⭐ 25 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/ClawixAI/clawix) · 组织维护

**自托管多智能体编排平台：隔离运行与协调 AI agents**

自托管的多智能体编排平台，供团队分配 agent 角色、设置用量预算并审查活动日志。每个 agent 在独立 Docker 容器中运行，具备 CPU/内存限制、只读挂载与无 root 权限的沙箱；支持将复杂任务拆解为子 agent DAG 由协调器聚合；提供三级作用域记忆、可插拔技能框架、RBAC、月度 token 预算与 Prometheus 监控。通过 Telegram 与 Web 仪表盘交付，技术栈为 NestJS + Next.js + PostgreSQL + Redis。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 运行于隔离沙箱 Docker 容器，含资源限制与只读挂载
- Swarm 编排：任务拆解为子 agent DAG，由协调器委托并聚合结果
- 三级作用域记忆（用户/团队/组织）与可插拔技能框架
- 多 Provider 接入：内置多个云端 Provider 及任意 OpenAI 兼容端点

## 适用场景

- 团队内部署多 agent 协作处理复杂任务并控制用量预算
- 通过 Telegram 或 Web 仪表盘与 agent 交互
- 需要容器隔离与审计日志的 agent 运行环境
- 接入自定义 OpenAI 兼容端点运行本地模型服务

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Self-hosted multi-agent AI orchestration platform
> L5:  Clawix is a self-hosted platform for coordinating AI agents. Teams can assign roles, set usage budgets and review a
> L36: Break complex tasks into sub-agent DAGs. The coordinator delegates, aggregates results, and handles failures -- all

## 星数曲线

```mermaid
xychart-beta
    title "ClawixAI/clawix 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-13", "2026-12-25"]
    y-axis "stars" 24 --> 27
    line [25, 26, 25, 25]
```

2026-11-26 25 → 2026-12-25 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `b43e76abad79` · [字段定义](../../DATASET.md)*
