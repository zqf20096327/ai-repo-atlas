# nyldn/claude-octopus

⭐ 4,617 · Shell · MIT · 推送 2026-12-26 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**多模型共识审查插件：让多个 AI 交叉校验同一任务再交付**

Claude Code 插件及跨宿主 CLI 工具，将同一研究、设计或编码任务分发给多个独立模型家族（Claude、Codex、Antigravity 等），收集带归因的结论并施加 75% 共识门控，在合并/交付前暴露模型间分歧。提供 49 条命令、64 项技能、31 种角色，覆盖多模型代码评审、PR 门控（GitHub Actions）、多模型议事面板与四阶段工作流。要求 Claude Code v2.1.346+ 或 Node 20+ 环境，支持 Linux/macOS/原生 Windows，也可作为独立 MCP Server 运行。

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

- 12 个外部 provider 集成 + 内置 Claude Code 宿主，3+ 模型家族共识门控
- GitHub Actions PR 共识门控，合并前要求多家族模型一致
- /octo:council 多模型角色议事面板（法定人数、否决门、预算上限）
- 四阶段 Double Diamond 生命周期工作流与成本/升级控制

## 适用场景

- 在代码合并前用多个模型交叉审查 PR，暴露单模型遗漏的问题
- 组织 3/5/7 席位的多模型面板对架构决策进行对抗式论证
- 对 OWASP 漏洞做多模型安全审计
- 本地接入 Ollama 免费运行多模型工作流

## 场景标签

`代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity 
> L13: **Claude-native first, Octopus for escalation.** Use Claude-native `/init`, `/review`, and `/security-review` for o
> L121: Single-model reviews share correlated blind spots. Octopus dispatches independent model families in parallel (for 

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4495 --> 4627
    line [4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570, 4578, 4580, 4587, 4588, 4591, 4595, 4601, 4603, 4606, 4613, 4616]
```

2026-11-27 4,506 → 2026-12-26 4,616（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8dc1faad34dd` · [字段定义](../../DATASET.md)*
