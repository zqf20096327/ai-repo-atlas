# lisresearchgroup/math-rsi

⭐ 77 · Lean · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lisresearchgroup/math-rsi) · [官网](https://lisresearchgroup.github.io/math-rsi/) · 组织维护 · 中文 README

**面向数学研究者的自改进 agent 研究工作流框架**

为 Claude Code 和 Codex 提供的数学发现与证明 agent 框架：共享的五阶段研究循环（Prepare→Route→Prove→Verify→Handoff）、六个领域插件（ECC、度-直径、超图等）、按问题的 workspace 记忆，以及可验证证明支持（Lean 4、DRAT 证书）。研究结果通过维护流程回灌改进基础工作流与插件。安装依赖 Git、Python 3.10+、pipx 与已登录的 agent CLI，部分案例证明尚待独立评审或缺少 Lean 形式化。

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
- 六领域插件与每问题 workspace 记忆（规范/wiki/证书/恢复状态）
- 可验证证明：Lean 4 形式化与 DRAT 证书
- mathrsi-meta-evolve 维护流程将研究证据回灌改进工作流

## 适用场景

- 在 Claude Code 或 Codex 中开展组合数学问题的文献调研与证明开发
- 对候选证明或证书进行检查与修复
- 将已确立的研究结果沉淀为可复用的插件方法

## 场景标签

`Agent 框架` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A self-improving agent harness for mathematical discovery and proof.** Readable Markdown skills and domain verifie
> L7: MathRSI pairs a shared base workflow with domain plugins and a per-problem research wiki, guiding Claude Code and Co
> L77: The main `mathrsi-research` skill coordinates **Prepare → Route → Prove → Verify → Handoff**, entering from current

## 星数曲线

```mermaid
xychart-beta
    title "lisresearchgroup/math-rsi 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 57 --> 78
    line [58, 63, 64, 66, 69, 71, 72, 74, 75, 76, 77, 77]
```

2026-11-20 58 → 2026-12-19 77（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2235a100d12a` · [字段定义](../../DATASET.md)*
