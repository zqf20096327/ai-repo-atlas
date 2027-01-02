# nyldn/claude-octopus

⭐ 4,629 · Shell · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护 · 中文 README

**多模型共识门控插件：多模型交叉审查开发任务再交付**

面向使用 Claude Code 等编码工具的开发者的多模型协调插件与 CLI：并行调度 Claude、Codex、Antigravity 等多个模型家族，收集带归属的评审结论，在 PR 合并、代码评审与四阶段工作流（Discover/Define/Develop/Deliver）之间施加 75% 共识门槛，暴露单一模型漏检的分歧。提供 49 条命令、64 项技能与 31 个角色，支持预算上限、成本模式与 fail-closed 归属记录；以 npm 全局 CLI 安装或作为 Claude Code 插件市场安装，要求 Claude Code v2.1.346+。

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

- 3+ 模型家族并行调度与 75% 共识门控
- GitHub PR 共识门（Actions）在合并前标记模型分歧
- 12 个外部 provider 集成，零外部 provider 也可启动（Claude 内置）
- octopus doctor/agent-summary 提供诊断与 provider 归属报告

## 适用场景

- 合并前让多个模型交叉审查 PR 并标记不一致结论
- 用多模型圆桌（council/debate）做架构决策
- 给编码工具接入本地 Ollama 作为免费评审席位

## 场景标签

`代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity 
> L121: Single-model reviews share correlated blind spots. Octopus dispatches independent model families in parallel (for 

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4516 --> 4638
    line [4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570, 4578, 4580, 4587, 4588, 4591, 4595, 4601, 4603, 4606, 4613, 4616, 4617, 4619, 4628, 4628]
```

2026-12-03 4,526 → 2027-01-02 4,628（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `52e23e8a5b7c` · [字段定义](../../DATASET.md)*
