# ZaxbyHub/opencode-swarm

⭐ 586 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ZaxbyHub/opencode-swarm) · 组织维护

**OpenCode 的多智能体编码编排插件：架构师分派、评审门禁把关**

以插件形式接入 OpenCode：一个 architect 智能体规划任务并分派给 coder、reviewer、test_engineer 等 26 个角色智能体，任务须通过评审与测试门禁才算完成，证据记录在 .swarm/ 目录且会话可恢复。内置 SAST、密钥扫描、依赖审计等本地质量门禁，支持 Balanced/Turbo/Full-Auto 等执行模式与 GitHub/GitLab PR 审查。运行需 Bun 1.3.13+ 或 Node 22.13+ 及 OpenCode 1.x/2.x。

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

- 26 个角色智能体的 hub-and-spoke 编排，写代码与评审由不同智能体分离
- 任务门禁流水线：评审、测试、SAST、密钥扫描、SBOM 生成等本地工具链
- 5 种执行模式（Balanced/Turbo/Lean Turbo/Full-Auto/Epic），支持无冲突任务并行
- 计划与证据存于 .swarm/ 目录，支持跨会话恢复

## 适用场景

- 让多个智能体协作完成带测试的编码任务
- 无人值守地批量处理 issue 标记的实现任务
- 对代码库做只读审计或对 PR 做评审与 CI 监控

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L12: OpenCode Swarm is a plugin for OpenCode. An architect agent plans the work and delegates each task to specialized a
> L38: Follow progress with `/swarm status` and inspect test and review results with `/swarm evidence`. Requirements: Bun 

## 星数曲线

```mermaid
xychart-beta
    title "ZaxbyHub/opencode-swarm 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 548 --> 589
    line [551, 555, 556, 558, 559, 557, 558, 559, 562, 566, 568, 571, 572, 575, 576, 578, 585, 586, 586]
```

2026-12-03 551 → 2027-01-01 586（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c9c5bc3531ae` · [字段定义](../../DATASET.md)*
