# ZaxbyHub/opencode-swarm

⭐ 559 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ZaxbyHub/opencode-swarm) · 组织维护

**OpenCode 插件：架构师智能体分派编码任务并做质量门禁**

为 OpenCode 提供的插件，采用 hub-and-spoke 编排：architect 智能体规划工作并分派任务给 26 个专职智能体（coder/reviewer/test_engineer/critic 等），每个任务需通过审查、测试与安全检查（SAST、密钥扫描、依赖审计等本地工具门禁）才算完成，门禁结果以证据形式记录在 .swarm/ 目录，支持会话中断后恢复。提供多种执行模式（Balanced/Turbo/Full-Auto/Epic）、GitHub/GitLab PR 审查和 GitHub Action 工作流。要求 Bun 或 Node.js 及 OpenCode 1.x/2.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个专职智能体的 hub-and-spoke 编排，写代码与审查分离
- 任务级门禁流水线：审查+测试+安全扫描通过才算完成，证据可检查
- 计划/证据/上下文存于 .swarm/，会话可恢复
- 支持任意 OpenCode 接入的模型，可按智能体分别设置

## 适用场景

- 在 OpenCode 中以多智能体流水线生成带测试的代码
- 让独立的 reviewer/test_engineer 智能体把关每项改动
- 通过 GitHub Action 对 issue 自动跑门禁实现流水线

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L12: OpenCode Swarm is a plugin for OpenCode. An architect agent plans the work and delegates each task to specialized a
> L16: - **Separate agents write and review.** One agent writes the code, a different agent reviews it, and a test enginee

## 星数曲线

```mermaid
xychart-beta
    title "ZaxbyHub/opencode-swarm 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 523 --> 562
    line [526, 527, 529, 531, 533, 536, 537, 540, 539, 540, 542, 544, 545, 548, 549, 550, 551, 555, 556, 558, 559, 559]
```

2026-11-12 526 → 2026-12-11 559（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `657fa3538bff` · [字段定义](../../DATASET.md)*
