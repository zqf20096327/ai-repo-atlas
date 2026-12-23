# nyldn/claude-octopus

⭐ 4,603 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**Claude Code 多模型共识编排插件：交叉审查减少单模型盲区**

以 Claude Code 插件和 npm CLI（@nyldn/octopus）形式分发的多模型编排工具：将同一任务并行分派给 Claude、Codex、Antigravity 等 3+ 模型家族及 12 个外部 provider 集成，收集带署名的结论并执行 75% 共识门控。提供 49 个命令、64 个技能、31 个角色，覆盖多模型代码评审、多角色议事、Double Diamond 四阶段交付流程，支持 GitHub Actions PR 共识门与预算上限控制。要求 Claude Code v2.1.346+ 与 Node 20+。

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

- 并行分派多模型家族并执行 75% 共识门控与署名归因
- 12 个外部 provider 集成（含本地 Ollama 离线运行）
- GitHub Actions 多模型 PR 共识门与预算/成本控制
- 31 角色、49 命令、64 技能及多宿主适配（Cursor/Codex CLI/OpenCode/MCP）

## 适用场景

- 合并 PR 前用多个模型交叉审查代码与安全漏洞
- 重大架构决策前组织多模型多角色议事
- 在本地用 Ollama 免费参与多模型共识流程

## 场景标签

`代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity 
> L13: **Claude-native first, Octopus for escalation.** Use Claude-native `/init`, `/review`, and `/security-review` for o
> L138: Claude Octopus coordinates twelve external provider integrations alongside the built-in Claude Code host (with twe

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4474 --> 4614
    line [4485, 4492, 4502, 4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570, 4578, 4580, 4587, 4588, 4591, 4595, 4601, 4603]
```

2026-11-24 4,485 → 2026-12-23 4,603（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1794e7d68f25` · [字段定义](../../DATASET.md)*
