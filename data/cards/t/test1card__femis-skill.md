# test1card/femis-skill

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/test1card/femis-skill) · [官网](https://github.com/test1card/femis-skill) · 个人维护

**给工程师与 AI agent 的 FEM/CAE 治理技能包**

以 SKILL.md 为路由的文本可移植 Agent Skill，指导 agent 完成材料分配、边界条件、建模选择与结果核验。按新装配体/修改模型/审查结果三种入口走五步流程：前置材料与 BC 表、烟囱测试与可视化检查点、5 项依赖结果前的检查、运行笔记与独立复审、DIAGNOSTIC/QUALIFIED 两态声明。附带 6 个零依赖 Python 标准库计算器（GCI 网格无关性等）、30 个领域参考文件、23 个冻结评测用例。自身不运行求解器，需配合外部 CLI/API/MCP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 stdlib 计算器（gci/yplus/units_check/rainflow/mac/hourglass_check），82 个测试函数 CI 覆盖
- 30 个按需加载的领域与求解器 field-note 参考文件
- GCI 计算器四态退出码：PASS=0 / INCONCLUSIVE=1 / REJECT=2 / WARN=3
- SKILL.md 为纯 Markdown，兼容多类 agent host，仅 live_eval.py 需外部 SDK

## 适用场景

- 仿真结果的网格无关性与 V&V 核验
- 让 AI agent 按流程做 FEM 模型设置与边界条件检查
- 对求解器计算声明做 DIAGNOSTIC/QUALIFIED 分级管理
- 无求解器环境下直接运行 GCI 计算器

## 场景标签

 · 领域:工程仿真/CAE 知识与流程治理

## 证据(README 行号)

> L1: # FEMis — A practical CAE playbook for engineers and AI coding agents
> L5: > Start with a STEP assembly, a solver model, or existing results. **FEMis** (*FEM* + *Themis*, Θέμις)
> L116: |`scripts/`|**6** stdlib engineering calculators (`gci.py`, `yplus.py`, `units_check.py`, `rainflow.py`, `mac.py`,

## 星数曲线

```mermaid
xychart-beta
    title "test1card/femis-skill 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23"]
    y-axis "stars" 8 --> 38
    line [10, 11, 13, 24, 35, 36, 36]
```

2026-11-24 10 → 2026-12-23 36（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c30c12dac1a9` · [字段定义](../../DATASET.md)*
