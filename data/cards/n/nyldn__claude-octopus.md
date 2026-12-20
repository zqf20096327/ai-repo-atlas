# nyldn/claude-octopus

⭐ 4,591 · Shell · MIT · 推送 2026-12-19 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**多模型共识编排工具：让多个 AI 模型交叉审查任务结果**

以 Claude Code 插件与 CLI 形式提供的多模型编排工具：将同一任务并行派发给 3 个以上模型家族（内置 Claude Code 宿主，另支持 Codex、Antigravity 等 12 个外部 Provider 接入），收集带归属的判定结果并应用 75% 共识门控。核心工作流包括多模型对抗式代码/PR 审查、多 LLM 人格评审团、以及四阶段（Discover→Define→Develop→Deliver）交付流程。默认休眠、需显式 /octo:* 调用；提供费用上限、hook-free 配置与多宿主适配（Codex CLI、Cursor、MCP Server 等）。要求 Claude Code v2.1.346+ 与 Node 20+。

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

- 并行派发多个模型家族并应用 75% 共识门控
- 内置 31 个角色、49 个命令、64 个技能
- 支持 Codex CLI、Cursor、MCP Server 等多宿主适配
- Ollama 提供免费本地模型参与

## 适用场景

- 合并 PR 前用多个模型交叉审查代码与安全问题
- 架构决策时组织多模型评审团讨论并要求多数同意
- 用四阶段流程驱动一个功能从调研到交付

## 场景标签

`代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity 
> L13: **Claude-native first, Octopus for escalation.** Use Claude-native `/init`, `/review`, and `/security-review` for o
> L121: Single-model reviews share correlated blind spots. Octopus dispatches independent model families in parallel (for 

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 4472 --> 4601
    line [4482, 4484, 4485, 4492, 4502, 4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570, 4578, 4580, 4587, 4588, 4591]
```

2026-11-21 4,482 → 2026-12-20 4,591（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `78b8ce318c64` · [字段定义](../../DATASET.md)*
