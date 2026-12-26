# datopian/openbases

⭐ 10 · Go · Apache-2.0 · 推送 2026-11-05 · [GitHub](https://github.com/datopian/openbases) · 组织维护

**为编码 agent 团队提供工作图谱协调层的自托管系统**

面向已运行多个编码 agent 的团队的工作协调层：以共享工作图谱（基于 Dolt 的 Beads）为控制平面，agent 在无 git 凭据的沙箱单元中无头运行，每次运行受预算约束，完成后由平台在 GitHub 上开拉取请求、由人合并。人通过浏览器、CLI（wg）、API 或 MCP 接入；调度、健康检查与对账为普通代码，模型仅用于判断类任务。状态为 alpha，五个 base 中四个已运行，第五个（改进/学习）仅完成设计；Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 人员与 agent 读写同一工作图谱（Beads on Dolt），经浏览器、MCP、CLI 或 API
- agent 沙箱运行、无 git 凭据，平台代开 PR、人工合并
- 每次运行按 bead/项目/单元三级预算上限事前校验
- 工作图谱、调度与预算等能力分五个 base 组织，状态表逐项列出

## 适用场景

- 追踪团队多个 Claude Code/Codex agent 在做什么、被什么阻塞
- 给 agent 运行设置预算上限并按 bead 归属成本
- 让 agent 的产出经 PR 审核后才落地仓库
- 会议转录经人工审核后转成工作项或知识条目

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A work graph for coding agents.
> L20: agile data consultancy that builds it. It is for teams already running Claude Code,
> L79: hand it off: Gas Town, Paperclip, Claude's Agent Teams, Optio. OpenBases is an orchestrator with the

## 星数曲线

```mermaid
xychart-beta
    title "datopian/openbases 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fe5ae3f62c46` · [字段定义](../../DATASET.md)*
