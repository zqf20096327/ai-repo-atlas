# nyldn/claude-octopus

⭐ 4,588 · Shell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**Claude Code 多模型协同插件：多模型审查并在交付前暴露分歧**

以 Claude Code 为主宿的插件，同时适配 Codex、Cursor、OpenCode、Factory Droid 等宿主环境。默认休眠，用户显式运行 /octo:* 命令后启动升级路径；提供 31 个角色化 agent、56 个命令、64 个技能模块，并设 75% 共识门以标记多模型间的分歧。集成 claude-mem 等实现跨会话记忆，Dark Factory 模式可从规格自主执行研究到交付的流水线。要求 Claude Code v2.1.346+，Windows 需经 WSL 或 SSH 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 12 个外部 provider 集成，零外部 provider 亦可运行
- 75% 共识门在交付前标记多模型分歧
- 31 个角色 agent、56 个命令、64 个技能，默认休眠、显式调用
- 支持 Claude Code、Codex、Cursor (MCP)、OpenCode、Droid 等多种宿主安装

## 适用场景

- 让多个模型对同一研究、设计或编码任务给出意见并对比分歧
- 对项目做多模型对抗式审查
- 按任务选择架构、调试或 TDD 等工作流
- 从规格出发自动执行完整交付流水线

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity C
> L5: **Claude-native first, Octopus for escalation.** Use Claude-native `/init`, `/review`, and `/security-review` when C
> L17: 🐙 **Research, build, review, and ship — with twelve external providers checking the host's work.** Claude-native ha

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4462 --> 4599
    line [4473, 4482, 4484, 4485, 4492, 4502, 4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570, 4578, 4580, 4587, 4588]
```

2026-11-20 4,473 → 2026-12-19 4,588（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1792642711de` · [字段定义](../../DATASET.md)*
