# nyldn/claude-octopus

⭐ 4,603 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护 · 中文 README

**让多个 AI 模型对同一任务给出意见并在交付前暴露分歧的 Claude Code 插件**

以 Claude Code 插件与 npm CLI 两种形式提供的多模型共识工具：将同一编码、评审、研究任务并行分派给 Claude 及 12 个外部 provider（Codex、Copilot、Qwen、Ollama、OpenRouter 等），汇总带归属的结论并施加 75% 共识门槛，分歧在报告中显式呈现。核心工作流包括多模型对抗式 PR 评审（可接入 GitHub Actions）、多模型人格议事面板（法定人数、否决门、预算上限）与四阶段 Double Diamond 生命周期。默认休眠，仅手动 /octo:* 调用；要求 Claude Code v2.1.346+，Node 20+。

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

- 12 个外部 provider 集成加内置 Claude Code 宿主，并行分派后应用 75% 共识门
- /octo:council 多模型人格面板，支持 quorum 规则、critical-veto 门与预算上限
- GitHub Actions 多模型 PR 共识门（GitHub Action 可复用）
- 31 个 persona、49 个命令、64 个技能；octopus doctor/agent-summary 提供诊断与 provider 归属

## 适用场景

- 合并前让多模型交叉评审 PR，暴露单模型漏掉的逻辑与安全问题
- 架构决策前召集多模型家族的议事面板（如是否拆分服务）
- 以多模型共识门控驱动四阶段任务交付流程

## 场景标签

`代码审查` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity 
> L121: Single-model reviews share correlated blind spots. Octopus dispatches independent model families in parallel (for 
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `546523b5f349` · [字段定义](../../DATASET.md)*
