# nyldn/claude-octopus

⭐ 4,628 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护 · 中文 README

**为开发者提供多模型共识编排的 Claude Code 插件与 CLI**

作为 Claude Code 插件与跨主机 CLI 运行的多模型协调层：将同一任务分派给 Claude、Codex、Antigravity 等多个模型家族，收集带署名的裁决并按 75% 共识门槛处理分歧。提供 31 个 persona、49 个命令、64 个技能，覆盖多模型代码审查、persona 议事面板、Double Diamond 四阶段交付流程；支持 GitHub Actions PR 共识门禁、MCP Server 暴露、成本上限与 hook-free 清单。依赖 Claude Code v2.1.346+，Node 20+ 与 Git。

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

- 3+ 模型家族并行分派与 75% 共识门（fail-closed 署名记录）
- 49 命令 / 64 技能 / 31 persona，含多模型审查、议事、研究、安全审计
- GitHub Actions 多模型共识 PR 门禁（阈值可配置）
- 支持 Codex CLI、Cursor、Factory AI Droid、OpenCode 等多主机及独立 MCP Server

## 适用场景

- 合并 PR 前用多个模型家族交叉审查代码差异
- 对架构决策组织多模型对抗式议事并获得共识裁决
- 在安全敏感环境中以 hook-free 模式运行多模型工作流
- 为多模型协作生成紧凑的代码库结构地图

## 场景标签

`代码审查` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity 
> L13: **Claude-native first, Octopus for escalation.** Use Claude-native `/init`, `/review`, and `/security-review` for o

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4512 --> 4638
    line [4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570, 4578, 4580, 4587, 4588, 4591, 4595, 4601, 4603, 4606, 4613, 4616, 4617, 4619, 4628, 4628]
```

2026-12-02 4,522 → 2027-01-01 4,628（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `964c1e5889d0` · [字段定义](../../DATASET.md)*
