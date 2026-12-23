# lisresearchgroup/math-rsi

⭐ 80 · Lean · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lisresearchgroup/math-rsi) · [官网](https://lisresearchgroup.github.io/math-rsi/) · 组织维护 · 中文 README

**面向数学研究者的 Claude Code/Codex 自改进 agent 工作流框架**

为 Claude Code 和 Codex 提供的数学发现与证明 agent 框架，由可读的 Markdown skills 与领域验证器组成。结构分三层：base 通用研究流程、plugins 领域插件与检查器、task workspace 保存问题规约、wiki、证明与恢复状态。主 skill 按五阶段循环组织，验证支持 Lean 4 与 DRAT 证书；研究成果经维护流程反馈改进 base 与插件。依赖 Git、Python 3.10+、pipx 与已登录的 agent CLI，通过 git clone 加 pipx 安装，也可直接在客户端中打开仓库使用。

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

- 共享五阶段研究流程：Prepare→Route→Prove→Verify→Handoff
- 三层结构：base 工作流、领域插件、任务 workspace 记忆
- 可验证证明输出（Lean 4、DRAT 证书）
- mathrsi-meta-evolve 维护流程将研究证据转化为工作流改进

## 适用场景

- 为新的数学问题开展文献调研与证明路线探索
- 用 Lean 4 验证候选数学证明
- 让 Claude Code 与 Codex 交叉评审同一证明
- 复用领域插件开展编码理论、图论等方向研究

## 场景标签

`科研工具` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A self-improving agent harness for mathematical discovery and proof.** Readable Markdown skills and domain verifie
> L7: MathRSI pairs a shared base workflow with domain plugins and a per-problem research wiki, guiding Claude Code and Co

## 星数曲线

```mermaid
xychart-beta
    title "lisresearchgroup/math-rsi 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 63 --> 81
    line [64, 66, 69, 71, 72, 74, 75, 76, 77, 78, 79, 80]
```

2026-11-24 64 → 2026-12-23 80（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5d67fa9d2121` · [字段定义](../../DATASET.md)*
