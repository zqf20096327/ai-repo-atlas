# nyldn/claude-octopus

⭐ 4,595 · Shell · MIT · 推送 2026-12-20 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护 · 中文 README

**多模型共识网关插件：让多个 AI 交叉审查任务分歧**

以 Claude Code 插件/CLI 形式运行的多模型编排工具：将同一任务并行派发给 Claude、Codex、Antigravity 等多个模型家族，收集带署名的评审结论并施加 75% 共识门槛，分歧会在合并前被标出。提供 49 个命令与 64 个技能，覆盖 PR 共识门禁、多模型议事面板、Double Diamond 四阶段交付等流程，含成本上限与失败归因记录。需 Claude Code v2.1.346+，Node 20+，支持 Windows/Linux/macOS 原生运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 12 个外部 provider 集成加内置 Claude Code 宿主，75% 共识门禁
- GitHub Actions PR 共识门禁（octo-pr-gate action）
- /octo:council 多模型议事面板，含法定人数、否决门与预算上限
- octopus map 生成结构化代码库地图供多模型共享上下文

## 适用场景

- 合并 PR 前要求多个模型家族一致通过
- 重大架构决策召集多模型面板辩论
- 开发流程各阶段用共识门禁把控质量

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity 
> L13: **Claude-native first, Octopus for escalation.** Use Claude-native `/init`, `/review`, and `/security-review` for o
> L121: Single-model reviews share correlated blind spots. Octopus dispatches independent model families in parallel (for 

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4473 --> 4606
    line [4484, 4485, 4492, 4502, 4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570, 4578, 4580, 4587, 4588, 4591, 4595]
```

2026-11-22 4,484 → 2026-12-21 4,595（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `32619ffd446e` · [字段定义](../../DATASET.md)*
