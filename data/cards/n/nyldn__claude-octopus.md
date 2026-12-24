# nyldn/claude-octopus

⭐ 4,606 · Shell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**多模型共识门禁的 Claude Code 插件：分发同一任务给多个模型并标记分歧**

以 Claude Code 为宿主的插件/CLI 工具，将研究、设计或编码任务并行分发给 12 个外部模型提供方（Codex、Antigravity CLI、Copilot、Qwen、Ollama、Perplexity、OpenRouter 等），收集带归属的评审结论并施加 75% 共识门禁，标记模型间分歧。核心命令覆盖多模型代码评审、多席位 persona 议事会、双钻四阶段交付流程，并提供 GitHub Actions PR 门禁、成本上限、hook-free 清单与对 Codex CLI/Cursor/OpenCode 等 10+ 宿主的适配。需 Claude Code v2.1.346+ 与 Node 20+。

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

- 12 个外部提供方集成，内置 Claude Code 宿主，3+ 模型族共识门禁（75%）
- /octo:review、/octo:council、/octo:embrace 等 49 条命令、31 persona、64 技能
- GitHub Actions 多模型共识 PR 门禁与 fail-closed 提供方归属记录
- 适配 Codex CLI、Cursor、OpenCode 等多宿主，并提供独立 MCP Server

## 适用场景

- 合并前让多个模型交叉评审代码与 PR，暴露单一模型的盲点
- 组织多模型议事会对架构决策进行结构化辩论
- 按双钻流程做多模型协作的功能开发与交付前共识评分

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4481 --> 4617
    line [4492, 4502, 4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570, 4578, 4580, 4587, 4588, 4591, 4595, 4601, 4603, 4606]
```

2026-11-25 4,492 → 2026-12-24 4,606（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `36316af3fe9f` · [字段定义](../../DATASET.md)*
