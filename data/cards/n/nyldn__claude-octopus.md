# nyldn/claude-octopus

⭐ 4,613 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护 · 中文 README

**多模型交叉评审插件：发布前暴露模型间分歧**

以 Claude Code 插件与 npm CLI 形式分发的多模型协作工具：将同一研究、设计或编码任务并行派发给多个模型家族（如 Claude + Codex + Antigravity 及 12 个外部 provider 集成），汇总带署名的结论并施加 75% 共识门禁，未达共识即标记分歧。提供 49 个命令、64 个技能与 31 个角色，覆盖多模型评审、角色辩论面板、Double Diamond 四阶段交付与 OWASP 安全审计；支持预算上限、fail-closed 署名与 hook-free 适配多种宿主。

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

- 75% 共识门禁：跨模型家族分歧在评审/合并前被标记
- 12 个外部 provider 集成 + 内置 Claude Code 宿主
- /octo:council 多模型角色辩论（法定人数、否决门、预算上限）
- GitHub Actions 一键 PR 共识门禁与 MCP Server 输出

## 适用场景

- 合并 PR 前让多模型交叉审查代码与安全漏洞
- 重大架构决策时组织多模型辩论面板
- 用 Double Diamond 流程做共识门禁的任务交付
- 在无 shell hook 的环境中部署多模型工作流

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity 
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `af761f370312` · [字段定义](../../DATASET.md)*
