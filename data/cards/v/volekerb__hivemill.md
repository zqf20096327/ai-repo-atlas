# volekerb/hivemill

⭐ 56 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/volekerb/hivemill) · [官网](https://hivemill.dev) · 个人维护

**自托管的 Claude Code 多智能体流水线：验证后合并 PR**

以 Go 编写的自托管 runner，围绕 Claude Code 组织软件开发流程：用户编写带验收标准与证明（test:/cmd:/flow:/manual:）的任务，每个任务启动一个 Claude Code 会话实现，Stop-hook 门控重新运行全部证明，再由独立的只读 judge 会话将 diff 的每个行为变更映射到验收标准并给出 MERGE/REJECT/HOLD 判定，最终由确定性代码机械合并。包含 boss 对话、planner 任务队列、预算与用量上限、SQLite 快照备份、systemd/launchd 守护与晨报。旧版聊天 agent 角色链已被 runner 取代，旧角色目录保留但不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五角色结构：boss、planner、任务会话、judge 为 Claude Code 会话，runner 为无模型的确定性 Go 代码
- Stop-hook 门控在会话停止前重跑每个 test:/cmd: 证明
- 只读 judge 将 diff 中每个行为变更映射到验收标准，输出 MERGE/REJECT/HOLD
- 预算、用量上限、SQLite 备份与每 PR 成本报告

## 适用场景

- 让 Claude Code 会话自主完成任务并按验收标准自动合并
- 控制多会话开发的成本与用量上限
- 无人值守运行代理流水线并每日收到合并与失败摘要

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Every merged PR proven against its spec, at a known cost. A self-hosted runner for Claude Code: one session per tas
> L35: You write a task with acceptance criteria. Each criterion names its proof. Hivemill starts one Claude Code session 
> L37: There are five roles: four are Claude Code sessions, and the fifth, the runner, is deterministic Go code.

## 星数曲线

```mermaid
xychart-beta
    title "volekerb/hivemill 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 37 --> 57
    line [38, 39, 40, 42, 43, 44, 46, 47, 50, 53, 54, 55, 56, 56]
```

2026-11-20 38 → 2026-12-19 56（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `30eb645bc086` · [字段定义](../../DATASET.md)*
