# ZaxbyHub/opencode-swarm

⭐ 566 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ZaxbyHub/opencode-swarm) · 组织维护

**OpenCode 的多智能体编码编排插件：架构师分派、门禁评审后交付**

面向 OpenCode 用户的插件：由架构师 agent 制定分阶段实现计划，将任务委派给 26 个专职 agent（coder、reviewer、test_engineer、critic、sme 等），任务需通过评审与测试门禁（SAST、密钥扫描、树-sitter 语法校验、质量预算等本地工具）才算完成，证据存于 `.swarm/` 目录支持会话恢复。提供 Balanced/Turbo/Lean Turbo/Full-Auto/Epic 五种执行模式、GitHub/GitLab PR 审查与 GitHub Action 工作流。要求 Bun 1.3.13+ 或 Node.js 22.13+ 与 OpenCode 1.x/2.x，模型可任意指定，部分 OpenCode Zen 模型无需 API key。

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

- hub-and-spoke 编排：architect 计划分派，读写与评审由不同 agent 分离
- 任务级门禁流水线：QA、SAST、密钥扫描、变异测试等，通过才计入完成
- 五种执行模式，独立任务可在隔离 worktree 并行
- 26 个 agent 含 critic 家族（幻觉/漂移/架构校验）与知识策展 agent

## 适用场景

- 让多个 agent 分工完成带测试的功能开发
- 对工作树或提交区间做整体 diff 评审
- 通过 GitHub Action 对 issue 触发门禁式自动实现
- 跨会话恢复中断的编码计划与证据记录

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L12: OpenCode Swarm is a plugin for OpenCode. An architect agent plans the work and delegates each task to specialized a
> L38: Follow progress with `/swarm status` and inspect test and review results with `/swarm evidence`. Requirements: Bun 
> L189: Swarm works with any provider that OpenCode supports. On OpenCode 1 the architect's model is chosen in the OpenCod

## 星数曲线

```mermaid
xychart-beta
    title "ZaxbyHub/opencode-swarm 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 533 --> 569
    line [536, 537, 540, 539, 540, 542, 544, 545, 548, 549, 550, 551, 555, 556, 558, 559, 557, 558, 559, 562, 566, 566]
```

2026-11-19 536 → 2026-12-18 566（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `beaa4498de4c` · [字段定义](../../DATASET.md)*
