# lisresearchgroup/math-rsi

⭐ 71 · Lean · MIT · 推送 2026-12-01 · [GitHub](https://github.com/lisresearchgroup/math-rsi) · [官网](https://lisresearchgroup.github.io/math-rsi/) · 组织维护 · 中文 README

**面向数学发现与证明的自我改进 agent 工作流框架**

为 Claude Code 与 Codex 提供的数学研究 agent 框架：以共享的五阶段研究流程（Prepare→Route→Prove→Verify→Handoff）为基座，配合六个领域的数学插件（组合数学、编码理论、超图极值等）与每问题独立的工作区记忆（wiki、证明、证书、恢复状态）。证明验证依赖 Lean 4 形式化与 DRAT 证书，研究结果经维护流程回馈改进基座与插件。通过 pipx 安装 CLI 或直接在客户端调用技能，支持跨模型独立评审（如经 MCP 让 Codex 评审 Claude Code 的证明）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五阶段共享研究流程 mathrsi-research，跨领域复用
- 六个领域插件与可验证证明（Lean 4、DRAT 证书）
- 任务工作区记忆：规格、wiki、证明与恢复状态
- mathrsi-meta-evolve 维护流程将研究证据转为基座改进

## 适用场景

- 为组合数学/离散数学问题组织文献调研到形式化证明的完整流程
- 用 Lean 4 与 DRAT 证书对候选证明做可复现验证
- 管理多个未完成证明的恢复与迭代
- 通过跨模型评审交叉检查数学证明

## 场景标签

`Agent 框架` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A self-improving agent harness for mathematical discovery and proof.** Readable Markdown skills and domain verifie
> L7: MathRSI pairs a shared base workflow with domain plugins and a per-problem research wiki, guiding Claude Code and Co
> L76: The main `mathrsi-research` skill coordinates **Prepare → Route → Prove → Verify → Handoff**, entering from current

## 星数曲线

```mermaid
xychart-beta
    title "lisresearchgroup/math-rsi 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 38 --> 74
    line [41, 58, 63, 64, 66, 69, 71, 71]
```

2026-11-19 41 → 2026-12-06 71（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6659b6573850` · [字段定义](../../DATASET.md)*
