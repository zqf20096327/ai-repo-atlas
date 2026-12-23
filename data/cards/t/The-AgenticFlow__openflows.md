# The-AgenticFlow/openflows

⭐ 51 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/The-AgenticFlow/openflows) · [官网](https://openflows.dev) · 组织维护

**自托管 AI 开发团队：多个 agent 协作完成 GitHub issue 到合并**

OpenFlows 是一个开源、自托管的系统，在 Coder 工作区上协调多个 AI agent 完成 GitHub 仓库的开发流程：NEXUS 协调与恢复、FORGE 制定并执行计划、SENTINEL 先审计划再审代码（含安全与测试）、VESSEL 监控 CI 并合并、LORE 维护文档。实现者与审查者使用独立工作区，审查者可要求提供测试证据而不进入实现者工作区。协调与审计记录存于共享存储，支持多仓库租户隔离，需要人工决策时请求人工介入。运行依赖 Docker、python3、GitHub App 安装权限与模型服务商 API key。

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

- 五类 agent 分工：计划、实现、审查、CI 合并、文档
- 审查者与实现者隔离工作区，可要求测试证据
- 多仓库租户隔离，各自绑定控制器工作区与 Redis 命名空间
- 支持 Docker 单机与 Kubernetes（含 AWS EKS 模板）部署

## 适用场景

- 在自托管基础设施上让 agent 自动处理 GitHub issue 并产出 PR
- 让审查 agent 在独立工作区对实现进行安全与测试审查
- 多仓库团队按租户隔离运行自动化开发流程

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One agent implements the GitHub issue. Another reviews it from a separate Coder workspace.
> L29: - **From issue to merge:** agents plan, implement, review, and merge changes after the required checks pass.
> L38: You need Docker, `curl`, `python3`, access to a GitHub repository where you can install the OpenFlows App, and an A

## 星数曲线

```mermaid
xychart-beta
    title "The-AgenticFlow/openflows 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-24 51 → 2026-12-23 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8c6081ec8464` · [字段定义](../../DATASET.md)*
