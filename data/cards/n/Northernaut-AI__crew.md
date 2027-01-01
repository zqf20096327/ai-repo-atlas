# Northernaut-AI/crew

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Northernaut-AI/crew) · 组织维护

**给代码仓库运行 planner/worker/reviewer agent 团队并需人工审批**

基于 Pi 编码 agent 运行的 npm CLI 工具：在仓库上调度 planner、worker、reviewer 三个角色的任务，计划与推送前需人工批准，northernaut-pi 权限门检查每个工具调用，reviewer 在不同模型上复核 diff 并重跑测试（至多 3 轮）。每个步骤写入日志，任务可在崩溃后用 `crew resume` 续跑；默认每任务成本上限 5 美元。提供本地 web 面板（127.0.0.1 + token）用于审批、GitHub 看板与设置，可经 Tailscale 从手机访问。支持 Docker 沙箱、CI 模式与 Claude Code 引擎。状态为 alpha，接口可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 计划与推送前的强制人工审批，Tier 2 文件默认需人工介入
- 权限门检查每个工具调用，步骤无法读取 crew 自身状态
- reviewer 使用不同模型的 diff 复核与测试重跑（≤3 轮）
- 每步写日志，`crew resume` 从上一步续跑；本地 web 审批面板

## 适用场景

- 让 agent 团队在仓库里按计划完成编码任务，同时保留审批控制
- 在 CI 中无人值守跑完整任务，停在 PR 处等待审查
- 从手机/Tailscale 远程审批任务计划与命令

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: crew: an agent team for your repo that asks before it acts
> L14: crew runs a **planner, a worker and a reviewer** on your repo with Pi, the coding agent. You approve the plan. You 
> L45: **You need:** Node.js 24 (22.19 at least), Pi 1.5.2, `git`, the GitHub CLI `gh` (logged in), and Git Bash on Window

## 星数曲线

```mermaid
xychart-beta
    title "Northernaut-AI/crew 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 11 --> 21
    line [12, 15, 17, 18, 20, 20]
```

2026-12-19 12 → 2027-01-01 20（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ec7a9a172d38` · [字段定义](../../DATASET.md)*
