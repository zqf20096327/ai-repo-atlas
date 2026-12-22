# lisresearchgroup/math-rsi

⭐ 79 · Lean · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lisresearchgroup/math-rsi) · [官网](https://lisresearchgroup.github.io/math-rsi/) · 组织维护 · 中文 README

**数学发现的自我改进 agent 工作流，供 Claude Code/Codex 使用**

MathRSI 将共享的五阶段研究循环（Prepare→Route→Prove→Verify→Handoff）与领域插件和每个问题的研究 wiki 配对，引导 Claude Code 与 Codex 完成文献调研、路线选择、证明开发、审查、验证与交付；已验证结果与失败诊断通过独立维护流程回流，改进共享基础工作流与插件。证明可用 Lean 4、DRAT 等可验证证书支撑。需 Git、Python 3.10+、pipx 与已登录的 agent CLI，通过 git clone 与 pipx 安装，也可直接在客户端中打开克隆目录使用。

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

- 五阶段研究循环 + 领域插件 + 任务工作区三层架构
- 可验证证明支撑（Lean 4 形式化、DRAT 证书）
- mathrsi-meta-evolve 维护流程将研究证据转化为工作流改进
- 支持跨模型独立审查（如经 MCP 让另一客户端审查证明）

## 适用场景

- 组织数学问题研究：从文献调研到证明交付的完整流程
- 对组合证明用 Lean 4/DRAT 证书做验证与修复
- 在多个数学领域插件间路由不同类型的问题
- 积累研究证据持续改进共享工作流与插件

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **A self-improving agent harness for mathematical discovery and proof.** Readable Markdown skills and domain verifie
> L7: MathRSI pairs a shared base workflow with domain plugins and a per-problem research wiki, guiding Claude Code and Co

## 星数曲线

```mermaid
xychart-beta
    title "lisresearchgroup/math-rsi 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 63 --> 80
    line [64, 66, 69, 71, 72, 74, 75, 76, 77, 78, 79]
```

2026-11-23 64 → 2026-12-22 79（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `442672521f5f` · [字段定义](../../DATASET.md)*
