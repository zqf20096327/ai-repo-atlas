# ZaxbyHub/opencode-swarm

⭐ 558 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ZaxbyHub/opencode-swarm) · 组织维护

**OpenCode 插件：以架构师 Agent 团队执行编码任务并通过质检门禁**

为 OpenCode 提供插件形式的编码任务编排：架构师 Agent 规划工作并分派给专职 Agent——编码、评审、测试、文档、SME 咨询等 20 余种角色；静态分析、密钥扫描与依赖审计作为每任务的工具步骤运行，任务须通过必需门禁才标记完成。支持多种会话执行模式（Balanced/Turbo/Full-Auto/Epic）与项目级模式配置，状态保存在 .swarm/ 目录可恢复会话。提供 13 种语言的 tree-sitter 解析校验，并可经 GitHub Action 在 issue 触发流水线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 架构师主导的多 Agent 编排：coder/reviewer/test_engineer 等角色分工与门禁流程
- 每任务安全检查：SAST、密钥扫描、依赖审计与 shell 写入检测
- 5 种会话执行模式与 Epic 模式的并行 worktree 执行
- 13 种语言配置文件带 tree-sitter 解析校验

## 适用场景

- 让 AI 以多角色流水线完成一个带测试的功能实现
- 无人值守运行编码任务并用 Full-Auto 权限策略管控风险动作
- 在 GitHub issue 上打标签触发自动实现流水线
- 对代码库做只读的并行深度审计

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: OpenCode Swarm is a plugin for OpenCode. A single coding session becomes a team: an architect agent plans the work 
> L25: Requirements: Bun 1.3.13 or newer, or Node.js 22.13 or newer. Supported hosts are OpenCode 1.x (1.18.29 or newer re
> L170: Swarm works with any provider that OpenCode supports. Model IDs change over time, so check your provider's current

## 星数曲线

```mermaid
xychart-beta
    title "ZaxbyHub/opencode-swarm 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 514 --> 562
    line [518, 522, 523, 526, 527, 529, 531, 533, 536, 537, 540, 539, 540, 542, 544, 545, 548, 549, 550, 551, 555, 556, 558, 558]
```

2026-11-08 518 → 2026-12-08 558（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8d685b26a54c` · [字段定义](../../DATASET.md)*
