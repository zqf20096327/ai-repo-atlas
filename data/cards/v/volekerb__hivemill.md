# volekerb/hivemill

⭐ 46 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/volekerb/hivemill) · [官网](https://hivemill.dev) · 个人维护

**自托管的 Claude Code 任务流水线：验收证明与 judge 合并门控**

一个用 Go 编写的自托管运行器，围绕 Claude Code 会话组织软件工厂：每个任务启动一个实现会话，Stop-hook 门用代码重跑 test:/cmd: 验收证明，再由一个全新的只读 judge 会话将 diff 中每处行为变化映射到验收标准并给出 MERGE/REJECT/HOLD，全部通过后机械合并。四个 AI 角色（boss/planner/任务会话/judge）之外的工作由无模型的确定性运行器完成，含任务预算、用量上限、守护进程、会话恢复、备份与晨报。旧版 Python 聊天 agent 链路已暂停并计划移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- spec 门要求每条验收标准命名其证明形式（test:/cmd:/flow:/manual:）
- judge 会话只读且未参与写码，映射每个行为变化到标准后裁决
- 任务级预算、项目级日/周上限与 Claude 计划 5 小时/7 天用量上限控制
- 守护进程 + reconcile 修复丢失会话，SQLite 快照或 Litestream 备份

## 适用场景

- 用自然语言规格驱动多任务自动实现与 PR 合并
- 给自动生成的代码加一道独立 judge 审查门
- 限制每个任务的模型调用成本并跟踪合并耗时

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L40: There are four AI roles. A deterministic Go runner, `hivemill`, does everything else.
> L49: The runner does the rest, with no model in the loop: the spec gate, the Stop-hook gate that re-runs the proofs, CI 

## 星数曲线

```mermaid
xychart-beta
    title "volekerb/hivemill 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1 --> 50
    line [5, 8, 17, 28, 30, 33, 34, 35, 38, 39, 40, 42, 43, 44, 46, 46]
```

2026-11-01 5 → 2026-12-06 46（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ea9444b228dd` · [字段定义](../../DATASET.md)*
