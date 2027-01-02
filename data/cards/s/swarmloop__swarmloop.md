# swarmloop/swarmloop

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/swarmloop/swarmloop) · 组织维护

**自托管的编码 agent 编排服务：按里程碑跑数天并审查每次变更**

以 Docker 服务形式自托管运行的编码 agent 编排系统，将一个里程碑拆为 backlog/epic/run 三级规划，每个子任务走固定的实现-检查-三审查者-CI-合并流程。失败的步骤连同原因自动退回 agent，主分支变动时服务自行 rebase，provider 用量受限时切换下一个 agent，崩溃后从日志恢复。支持 Claude、Codex 与 Cursor 作为各角色 agent，连接 GitHub/GitLab，全部 token 与花费记录进 PostgreSQL 并由实时面板展示。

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

- backlog/epic/run 三级规划器，任务按固定代码化流程流转
- 三个审查者并行读 diff，检查、审查与 CI 全绿才合并
- 自动 rebase 与冲突解决、红 main 修复、用量限制切换与崩溃恢复
- 每个 agent 步骤在无 root、只读根文件系统的全新容器中运行，API key 经代理注入

## 适用场景

- 让编码 agent 连续数天推进一个里程碑而无需人盯
- 在合并前强制每条变更通过自有检查、审查与 CI
- 按里程碑/epic 统计任务花费、耗时与退回次数

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ### Coding agents that work through a whole milestone for days, and check every change before it merges.
> L38: Three levels of planners: each backlog has a backlog planner that plans milestones with you, starts every task and 
> L110: - **Claude, Codex or Cursor** for each role, as `runtime:model:effort`, and each person can pick their own.

## 星数曲线

```mermaid
xychart-beta
    title "swarmloop/swarmloop 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-30 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9b0fff76e35d` · [字段定义](../../DATASET.md)*
