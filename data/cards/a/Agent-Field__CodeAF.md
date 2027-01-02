# Agent-Field/CodeAF

⭐ 1,012 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Agent-Field/CodeAF) · [官网](agentfield.ai/codeaf) · 组织维护

**面向开源模型的编码 agent 工厂：单窗口管理多项目多任务**

用 Go 编写、编译为单个二进制的 coding harness，专为开源/开放权重模型设计。用户以对话方式描述问题，系统拆分为任务树，每个任务在仓库私有副本与独立分支上运行，自带调度、测试检查与合并；通过 worker/planner/checker 三个模型席位为每类调用选模型，支持按任务设花费上限。内置 senior-dev、sec、review 三个子 harness，分别处理代码修改、本地安全审计与 PR 审查。当前为 early preview，README 自述可能有粗糙之处。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制运行，支持 darwin/linux/windows
- 对话拆分为任务树，任务在独立分支的仓库副本中运行
- worker/planner/checker 多席位模型分配与花费上限
- 内置 senior-dev、sec、review 子 harness 及自定义 subharness

## 适用场景

- 用开源模型驱动编码 agent 处理多个仓库的修复任务
- 一次对话拆出多项改动并自动测试合并到分支
- 对本地代码做安全审计并输出 SARIF/JSON 报告
- 在 CI、cron 或脚本中以 headless 方式运行编码任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L20: CodeAF is a coding harness built for open models, to get the most out of every
> L114: - **It does the middle.** It sizes the work, splits it, runs the parts where

## 星数曲线

```mermaid
xychart-beta
    title "Agent-Field/CodeAF 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 874 --> 1023
    line [886, 890, 895, 902, 906, 915, 919, 930, 938, 942, 950, 957, 961, 963, 969, 971, 976, 982, 986, 989, 993, 994, 1005, 1009, 1011, 1011]
```

2026-12-04 886 → 2027-01-02 1,011（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `dbde2add33f4` · [字段定义](../../DATASET.md)*
