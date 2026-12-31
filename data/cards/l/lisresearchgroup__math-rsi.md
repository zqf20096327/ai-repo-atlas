# lisresearchgroup/math-rsi

⭐ 87 · Lean · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lisresearchgroup/math-rsi) · [官网](https://lisresearchgroup.github.io/math-rsi/) · 组织维护 · 中文 README

**面向数学发现与证明的自我改进 agent 工作流框架**

MathRSI 为 Claude Code 与 Codex 提供一套共享的数学研究工作流：按 Prepare→Route→Prove→Verify→Handoff 五阶段推进文献调研、路线选择、证明构建、审查与交付，配套领域插件（编码理论、度-直径、Property B 等）与每题独立的工作区记忆，验证过的结果与失败诊断回流用于改进工作流本身。证明验证支持 Lean 4 与 DRAT 证书，可通过 MCP 接入跨模型独立审查。安装依赖 Git、Python 3.10+、pipx 与已登录的 agent CLI。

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

- 五阶段研究循环（Prepare/Route/Prove/Verify/Handoff）与工作区复用机制
- 领域插件架构，覆盖六个数学领域并附可验证证明（Lean 4、DRAT）
- 通过 MCP 可接入 Codex 等作为跨模型独立审查者
- 研究结果回流驱动工作流与插件的持续改进

## 适用场景

- 在 Claude Code 或 Codex 中开展新数学问题的文献调研与证明路线选择
- 对候选证明或证书进行检查与修复
- 恢复未完成的数学研究任务并复用工作区状态

## 场景标签

`工作流自动化` `科研工具` `Agent 框架` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5592f8fcb48b` · [字段定义](../../DATASET.md)*
