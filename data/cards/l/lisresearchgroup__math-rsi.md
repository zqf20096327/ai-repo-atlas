# lisresearchgroup/math-rsi

⭐ 77 · Lean · MIT · 推送 2026-12-15 · [GitHub](https://github.com/lisresearchgroup/math-rsi) · [官网](https://lisresearchgroup.github.io/math-rsi/) · 组织维护 · 中文 README

**数学发现的自我改进 agent 工作流：引导 Claude Code/Codex 完成研究与证明**

为 Claude Code 与 Codex 提供可读的 Markdown 技能与领域校验器，将共享的基础工作流与领域插件、任务工作区 wiki 组合，引导 agent 从文献调研、路线选择走到证明开发、审查、验证（Lean 4、DRAT 证书）与交接。研究证据经 mathrsi-meta-evolve 维护流程回流改进基础与插件。提供 7 个案例研究与 6 个领域插件；工作流与脚本 MIT 许可。依赖 Git、Python 3.10+、pipx 与已登录的 agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五阶段研究循环：Prepare → Route → Prove → Verify → Handoff
- 领域插件与校验器，可验证证明（Lean 4、DRAT）
- 任务工作区 wiki 记忆与恢复状态，研究结果回流改进工作流
- 支持 Claude Code 与 Codex，可通过 MCP 接入跨模型独立审查者

## 适用场景

- 让 agent 系统地调研文献并推进数学问题的证明
- 用 Lean 4 / DRAT 证书校验候选证明与组合构造
- 把研究结果沉淀为可复用的插件与共享工作流

## 场景标签

`工作流自动化` `编码 Agent` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A self-improving agent harness for mathematical discovery and proof.** Readable Markdown skills and domain verifie
> L7: MathRSI pairs a shared base workflow with domain plugins and a per-problem research wiki, guiding Claude Code and Co
> L76: The main `mathrsi-research` skill coordinates **Prepare → Route → Prove → Verify → Handoff**, entering from current

## 星数曲线

```mermaid
xychart-beta
    title "lisresearchgroup/math-rsi 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18"]
    y-axis "stars" 38 --> 80
    line [41, 58, 63, 64, 66, 69, 71, 72, 74, 75, 76, 77]
```

2026-11-19 41 → 2026-12-18 77（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `353def7f5ba8` · [字段定义](../../DATASET.md)*
