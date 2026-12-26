# lisresearchgroup/math-rsi

⭐ 84 · Lean · MIT · 推送 2026-12-25 · [GitHub](https://github.com/lisresearchgroup/math-rsi) · [官网](https://lisresearchgroup.github.io/math-rsi/) · 组织维护 · 中文 README

**给数学研究者提供自改进 agent 工作流：从选题到可验证证明**

以 Markdown 技能与领域验证器形式组织的 agent 工作框架：共享的 Prepare→Route→Prove→Verify→Handoff 五阶段研究循环，叠加六个领域插件（超图二着色、纠错码、度-直径、立方体子图等）与按问题维护的工作区 wiki（规格、证明、证书、恢复状态）。证明经 Lean 4 与 DRAT 等可验证形式输出；研究结果与失败诊断通过 mathrsi-meta-evolve 维护流程回流改进基础工作流与插件。依赖 Claude Code 或 Codex 客户端运行，支持跨模型审稿人。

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

- 共享五阶段研究循环与六领域插件的分层架构
- 工作区 wiki 记录问题、证明、证书与恢复状态
- 可验证证明输出（Lean 4、DRAT）
- 研究证据经维护流程回流改进工作流

## 适用场景

- 为组合数学、离散数学问题组织文献调研与证明路线选择
- 对候选证明或证书进行检查与修复
- 将已确立的数学结果整理为可复用的方法与报告

## 场景标签

`科研工具` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A self-improving agent harness for mathematical discovery and proof.** Readable Markdown skills and domain verifie
> L7: MathRSI pairs a shared base workflow with domain plugins and a per-problem research wiki, guiding Claude Code and Co
> L79: The main `mathrsi-research` skill coordinates **Prepare → Route → Prove → Verify → Handoff**, entering from current

## 星数曲线

```mermaid
xychart-beta
    title "lisresearchgroup/math-rsi 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 65 --> 85
    line [66, 69, 71, 72, 74, 75, 76, 77, 78, 79, 80, 82, 84]
```

2026-11-27 66 → 2026-12-26 84（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `420c47709180` · [字段定义](../../DATASET.md)*
