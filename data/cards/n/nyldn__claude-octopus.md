# nyldn/claude-octopus

⭐ 4,628 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护 · 中文 README

**给开发者用多模型共识审查代码与任务的多 LLM 编排插件**

Claude Code 插件与跨宿主 CLI：将同一研究、设计或编码任务分发给 Claude、Codex、Antigravity 等 3 个以上模型家族并行处理，收集带归属的判定结果并施加 75% 共识门槛，在合并前标出模型间分歧。提供 49 个命令、64 个技能与 31 个角色，覆盖对抗式代码审查、多人格议事面板、Double Diamond 四阶段交付流程与 GitHub Actions PR 共识门。默认休眠、需显式调用，预算上限与 fail-closed 归属记录每次运行的 provider 贡献情况。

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

- 12 个外部 provider 集成加内置 Claude Code 宿主，75% 共识门槛标记分歧
- 31 个角色、49 个命令、64 个技能，覆盖审查/议事/研究/安全审计等场景
- GitHub Actions 多模型共识 PR 门，合并前要求多家族模型一致
- octopus agent-summary 与 usage 提供 provider 贡献与花费记录

## 适用场景

- 合并 PR 前用多个模型家族交叉审查代码
- 用多模型议事面板对架构决策做对抗式讨论
- 对关键任务跑完整 Double Diamond 流程并设共识与预算门槛

## 场景标签

`代码审查` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity 
> L13: **Claude-native first, Octopus for escalation.** Use Claude-native `/init`, `/review`, and `/security-review` for o
> L121: Single-model reviews share correlated blind spots. Octopus dispatches independent model families in parallel (for 

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 4511 --> 4638
    line [4521, 4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570, 4578, 4580, 4587, 4588, 4591, 4595, 4601, 4603, 4606, 4613, 4616, 4617, 4619, 4628]
```

2026-12-01 4,521 → 2026-12-31 4,628（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7d9fc562a051` · [字段定义](../../DATASET.md)*
