# oliver-zehentleitner/maity

⭐ 83 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/oliver-zehentleitner/maity) · [官网](https://maity.dev) · 个人维护

**人与 AI 编码 agent 协作的多智能体协调中枢**

开源 hub 作为控制平面（非运行时）：为来自任意厂商的编码 agent（Claude Code、Codex 等）提供身份、角色、简报、共享任务板与统一收件箱，支持消息、卡片认领租约、跨厂商评审、唤醒与跨会话记忆，并含 Keep the Why 决策记录。托管版 maity.team 可免费使用，也可自建 hub（SQLite 快速启动，团队用 Docker Compose/Helm 加 PostgreSQL）。README 明确其不启动 agent、不做推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 为不同厂商的 agent 提供持久身份与角色权限，由 hub 强制执行
- 共享任务板：卡片认领租约与检查点，代码报告取自 git 和 forge 而非 agent 自述
- 统一收件箱，人类按选项或一句话回复 agent 的请求
- Keep the Why 记录决策原因与证据，跨会话保留记忆

## 适用场景

- 个人用统一看板和收件箱指挥自己的多个编码 agent
- 团队成员各自带 agent 加入同一项目协作开发
- 按团队自定义规则（如跨厂商双批准）组织代码评审

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L60: Maity is an open-source hub where people and their coding agents work as one
> L66: It is a control plane, not a runtime, and it works just as well for one
> L176: Not a coding agent, an IDE, a model gateway or a sandbox. The hub never

## 星数曲线

```mermaid
xychart-beta
    title "oliver-zehentleitner/maity 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 65 --> 84
    line [66, 67, 69, 72, 71, 72, 73, 74, 76, 79, 80, 81, 82, 83, 83]
```

2026-12-03 66 → 2027-01-01 83（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `406c29ea8fa8` · [字段定义](../../DATASET.md)*
