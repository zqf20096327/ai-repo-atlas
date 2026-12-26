# nyldn/claude-octopus

⭐ 4,616 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**给 Claude Code 用户做多模型共识审查的插件**

以 Claude Code 插件与独立 CLI（npm 包 @nyldn/octopus）形式发布的多模型协作工具：并行调度多个模型家族执行同一任务，收集带归因的判定并施加 75% 共识门控，在合并或交付前标出分歧。提供 PR 共识门控（GitHub Actions）、多人格小组审议、双钻四阶段工作流等 49 个命令，并附 Cost/预算上限、失败归因与免 hook 清单。需 Node 20+ 与 Claude Code v2.1.346+，亦适配 Codex CLI、Cursor、OpenCode 等宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个外部 provider 集成 + 内置 Claude Code 宿主，3+ 模型家族共识门控
- GitHub PR 共识门控可直接以 GitHub Action 形式接入
- 31 人格、49 命令、64 技能，含 council/debate/research 等工作流
- 成本预算上限（OCTOPUS_MAX_COST_USD）与贡献/降级归因记录

## 适用场景

- 合并 PR 前要求多模型一致通过审查
- 用多个模型家族对同一技术决策做对抗式审议
- 以共识门控跑完整的 Discover→Define→Develop→Deliver 流程

## 场景标签

`工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity 
> L13: **Claude-native first, Octopus for escalation.** Use Claude-native `/init`, `/review`, and `/security-review` for o

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4495 --> 4627
    line [4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570, 4578, 4580, 4587, 4588, 4591, 4595, 4601, 4603, 4606, 4613, 4616]
```

2026-11-27 4,506 → 2026-12-26 4,616（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `badb7c59bc40` · [字段定义](../../DATASET.md)*
