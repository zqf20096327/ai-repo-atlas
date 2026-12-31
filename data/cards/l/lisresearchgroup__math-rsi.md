# lisresearchgroup/math-rsi

⭐ 87 · Lean · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lisresearchgroup/math-rsi) · [官网](https://lisresearchgroup.github.io/math-rsi/) · 组织维护 · 中文 README

**面向数学研究的自改进 agent 工作流：从选题到可验证证明**

为 Claude Code 与 Codex 提供的 Markdown 技能与验证器集合：共享的五阶段研究流程（Prepare→Route→Prove→Verify→Handoff）、六个数学领域插件（Property B、纠错码、degree–diameter 等）与按任务维护的研究 wiki。证明与证书可经 Lean 4、DRAT 等验证；研究成果通过 mathrsi-meta-evolve 维护流程回流，用于改进基础工作流与插件。需 Git、Python 3.10+、pipx 及已登录的 agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 共享五阶段研究循环：Prepare → Route → Prove → Verify → Handoff
- 六个领域插件与任务工作区（wiki、证明、证书、恢复状态）
- 可验证证明输出：Lean 4 与 DRAT 证书
- mathrsi-meta-evolve 维护流程将研究证据转化为工作流/插件改进

## 适用场景

- 在 Claude Code 或 Codex 中对新数学问题做文献调研与证明路线选择
- 对候选证明或组合证书进行检查与修复
- 将已确立的研究结果整理为可复用的方法并交付

## 场景标签

`科研工具` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A self-improving agent harness for mathematical discovery and proof.** Readable Markdown skills and domain verifie
> L7: MathRSI pairs a shared base workflow with domain plugins and a per-problem research wiki, guiding Claude Code and Co
> L80: The main `mathrsi-research` skill coordinates **Prepare → Route → Prove → Verify → Handoff**, entering from current

## 星数曲线

```mermaid
xychart-beta
    title "lisresearchgroup/math-rsi 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 64 --> 89
    line [66, 69, 71, 72, 74, 75, 76, 77, 78, 79, 80, 82, 84, 85, 87, 87]
```

2026-12-02 66 → 2026-12-31 87（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cfbb78c54b04` · [字段定义](../../DATASET.md)*
