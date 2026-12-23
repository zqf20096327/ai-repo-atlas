# hivecommons/hive

⭐ 107 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/hivecommons/hive) · [官网](https://hive.hivecommons.dev/) · 组织维护

**给 AI coding agent 提供工作治理与审计的开源平台**

Hive 定位为 AI 编码代理的工作治理层（work-governance plane），明确声明自己不是模型网关或推理服务器。它把共享任务队列、项目规则、权限控制与评审记录连接起来，接入 GitHub/GitHub Enterprise，任务来源支持 GitHub Issues、GitHub Projects、Linear 与 Jira。机制包括任务认领防重复、预算与重试上限、外部文本的隐藏指令过滤、活动日志与评审审计记录（需启用）。代码与 agent 保留在用户侧，模型 key 不上传。Go 编写，支持 Docker Compose、Podman、Kubernetes 与托管部署。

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

- 任务认领、预算与重试限制，避免重复与失控运行
- 外部文本进入 agent 前做隐藏指令（prompt injection）过滤
- 权限治理：可设定查看/设置/合并权限并保留分支规则
- 活动日志与评审记录链接变更、评审与检查（需显式启用）

## 适用场景

- 让多个 AI agent 与人协作维护仓库并防止撞车
- 在放开 agent 自主性前先设定谁能做什么的边界
- 追踪 agent 提交的 PR 评审通过率与变更历史

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L21: Hive is the work-governance plane for AI coding agents that maintain repositories. It is not a model gateway or an 
> L103: An agent can write code. Hive connects agents to a shared queue, project rules and review records.
> L130: |Docker Compose|Compose quick start|

## 星数曲线

```mermaid
xychart-beta
    title "hivecommons/hive 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 87 --> 108
    line [88, 89, 91, 94, 95, 96, 99, 100, 101, 102, 104, 105, 106, 107, 107]
```

2026-11-24 88 → 2026-12-23 107（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fd28921f6632` · [字段定义](../../DATASET.md)*
