# changkun/wallfacer

⭐ 118 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/changkun/wallfacer) · [官网](https://changkun.de/tools/wallfacer/) · 个人维护

**自主工程平台：聊天写规格拆任务，Agent 编码并自审合并**

以 Go 编写的自主工程平台，围绕代码组织工程流程：在聊天中讨论想法，写成 spec 并拆分为任务，Agent 在独立副本与分支上并行执行，其他 Agent 审查结果，通过的工作被合并推送；每个步骤可开关控制自动化程度。提供看板视图跟踪任务状态、spec 协作编写、按计划触发任务的 routines 与全自动流程。本地运行，使用用户已有的模型账户，浏览器控制台选择工作目录，内置 wallfacer doctor 检查配置。未到 1.0，命令、设置、HTTP API 可能在版本间变动。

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

- Chat→spec→task 工作流，每个任务由独立 Agent 在独立分支执行
- Agent 互审机制：审查通过后自动合并推送
- 每步可独立开关的全自动/人工控制切换
- 浏览器控制台与 wallfacer doctor 配置检查

## 适用场景

- 把想法写成 spec 让多个 Agent 并行开发
- 一个想法聊完自动拆成任务看板推进
- 让 Agent 互审代码后自动合并进我的分支
- 按计划定时触发重复性工程任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: Wallfacer is an autonomous engineering platform. Agents write code faster than anyone can read it, so it brings the
> L15: It is open source and runs on your computer, with the accounts you already have: Latere, Claude, OpenAI, Grok Build

## 星数曲线

```mermaid
xychart-beta
    title "changkun/wallfacer 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2027-01-02"]
    y-axis "stars" 114 --> 119
    line [115, 116, 117, 118, 118]
```

2026-12-04 115 → 2027-01-02 118（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6fc9a3c91142` · [字段定义](../../DATASET.md)*
