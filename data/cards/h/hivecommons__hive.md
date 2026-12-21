# hivecommons/hive

⭐ 106 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/hivecommons/hive) · [官网](https://hive.hivecommons.dev/) · 组织维护

**AI 编码 agent 的仓库治理与协作调度平面**

Hive 定位为维护代码仓库的 AI 编码 agent 的治理层，自称不是模型网关或推理服务器。它将 agent 连接到共享任务队列、项目规则与评审记录，支持任务认领去重、预算与重试上限、权限分支规则、外部文本注入指令过滤，并提供动作日志与评审追踪。代码保留在 GitHub/GitHub Enterprise，任务可来自 GitHub Issues/Projects、Linear 或 Jira；贡献者可自带 agent 与模型密钥。部署方式包括 Docker Compose、Podman、Kubernetes 或托管服务。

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

- 为多个 agent 提供共享队列、任务认领与预算/重试限制
- 治理机制：权限设置、人工挂起、分支规则保留与提示注入过滤
- 评审与审计记录：链接变更、评审、检查与操作日志
- 支持 Docker Compose / Podman / Kubernetes / 托管多种部署方式

## 适用场景

- 让多个 AI agent 协作处理仓库的 issue、PR 与失败检查
- 对 agent 的可执行操作做事前权限管控与事后审计
- 团队中人与 agent 混合协作并避免重复劳动

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L21: Hive is the work-governance plane for AI coding agents that maintain repositories. It is not a model gateway or an 
> L103: An agent can write code. Hive connects agents to a shared queue, project rules and review records.

## 星数曲线

```mermaid
xychart-beta
    title "hivecommons/hive 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 86 --> 107
    line [87, 88, 89, 91, 94, 95, 96, 99, 100, 101, 102, 104, 105, 106, 106]
```

2026-11-22 87 → 2026-12-21 106（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8cb7b5aa4cad` · [字段定义](../../DATASET.md)*
