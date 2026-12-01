# The-AgenticFlow/openflows

⭐ 51 · Rust · MIT · 推送 2026-11-27 · [GitHub](https://github.com/The-AgenticFlow/openflows) · [官网](https://openflows.dev) · 组织维护

**自托管 AI 开发团队：把 GitHub issue 自动变成已审查的 PR**

OpenFlows 在 Coder 工作区内协调五个 AI agent（NEXUS 协调、FORGE 实现、SENTINEL 审查、VESSEL 处理 CI 与合并、LORE 维护文档），将 GitHub issue 转为经审查与检查通过的 pull request。协调与审计记录存于共享存储，支持多仓库租户隔离与中断恢复。通过 Docker 或 Kubernetes（含 EKS 模板）部署在自有基础设施上，需要 GitHub App 安装权限与模型 provider 的 API key，代码为 MIT 许可。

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

- 五 agent 流水线：分配→计划→计划先审→实现→代码审查→CI 合并
- 运行在自有基础设施，协调与审计记录保存在共享存储
- 多租户支持：每租户独立仓库绑定、controller 工作区与 Redis 命名空间
- 提供本地 Docker 快速启动与 AWS EKS 生产部署路径

## 适用场景

- 在自己的服务器上把 GitHub issue 自动转为已审查 PR
- 为多个仓库提供带租户隔离的 AI 开发流水线
- 需要计划先行审批与人工介入点的 agent 编排场景

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L24: OpenFlows coordinates AI agents inside Coder workspaces. A controller assigns work, checks plans before coding begi
> L26: - **From issue to merge:** agents plan, implement, review, and merge changes after the required checks pass.
> L35: You need Docker, `curl`, `python3`, access to a GitHub repository where you can install the OpenFlows App, and an A

## 星数曲线

```mermaid
xychart-beta
    title "The-AgenticFlow/openflows 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-12-01"]
    y-axis "stars" 43 --> 52
    line [44, 45, 44, 45, 51, 51]
```

2026-10-29 44 → 2026-12-01 51（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `d7f01a61b023` · [字段定义](../../DATASET.md)*
