# The-AgenticFlow/openflows

⭐ 51 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/The-AgenticFlow/openflows) · [官网](https://openflows.dev) · 组织维护

**自托管 AI 开发团队：将 GitHub issue 变成已评审的 PR**

OpenFlows 在 Coder 工作区内协调多个 AI agent：由 controller 分配任务，编码前先评审实现计划，变更经评审与 CI 后合并，并支持中断运行的恢复。Coder 负责提供工作区与模型访问，OpenFlows 负责交付流程协调并保存审计记录。支持多仓库多租户（各自绑定仓库、controller 工作区与 Redis 命名空间）。需 Docker、curl、python3 与模型 API key，源码构建另需 Rust；可通过 Docker Compose 单机运行，或在 AWS EKS 等 Kubernetes 上部署。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个角色化 agent（NEXUS/FORGE/SENTINEL/VESSEL/LORE）覆盖协调、实现、评审、CI 合并与文档维护
- 编码前由评审 agent 审批实现计划，通过必需检查后才合并
- 在自有基础设施上运行，协调与审计记录存于共享存储
- 多租户支持：每租户独立的仓库绑定、工作区与 Redis 命名空间

## 适用场景

- 在自托管环境里把 GitHub issue 自动流转为已评审的 pull request
- 团队需要 agent 工作流中保留人工决策点与审计记录
- 在 Kubernetes 上为多个仓库做隔离部署

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L24: OpenFlows coordinates AI agents inside Coder workspaces. A controller assigns work, checks plans before coding begi
> L26: - **From issue to merge:** agents plan, implement, review, and merge changes after the required checks pass.

## 星数曲线

```mermaid
xychart-beta
    title "The-AgenticFlow/openflows 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-21 51 → 2026-12-20 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `302234790874` · [字段定义](../../DATASET.md)*
