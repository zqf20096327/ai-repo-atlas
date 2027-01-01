# test1card/femis-skill

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/test1card/femis-skill) · [官网](https://github.com/test1card/femis-skill) · 个人维护

**FEM/CAE 仿真治理的 Agent 技能：网格无关性与 V&V 规则**

以 SKILL.md 为入口的 Agent Skill，为工程师与 AI agent 提供 FEM/CAE 工作手册：按三种情境（新装配体/改模型/审结果）路由到五步流程，包括求解前材料与边界条件核对表、冒烟测试与可视化检查点、依赖结果前的五项检查（单位/力平衡/GCI 网格无关性等）、运行记录与独立评审、DIAGNOSTIC/QUALIFIED 两态结论用语。附带零依赖 Python 3.10+ 计算器（gci.py、yplus.py、units_check.py 等 8 个脚本，128 个测试函数）、30 个按需加载的求解器领域笔记、40 条离线评测用例。技能本身不运行求解器，需配合 CLI/API/MCP 驱动 Ansys、Abaqus、OpenFOAM 等外部求解栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GCI 网格无关性计算器：3/4 网格校验，PASS/INCONCLUSIVE/REJECT/WARN 由退出码 0-3 区分
- 五步工作流：材料/BC 核对、冒烟测试、五项结果检查、运行记录与独立评审、两态结论用语
- 8 个 Python 3.10+ stdlib 计算器与 40 条冻结离线评测用例（含 8 对 accept/withhold 对照）
- 30 个按需加载的求解器领域笔记，经 references_index.json 索引

## 适用场景

- 让编码 agent 按流程完成一次含辐射换热的稳态热仿真并核验屏蔽件温度
- 对有限元结果做网格无关性 GCI 校验，决定结论可否标为 QUALIFIED
- 在 Ansys/Abaqus/OpenFOAM 等求解栈上为新装配体建立材料与边界条件核对清单

## 场景标签

 · 领域:工程仿真/知识技能

## 证据(README 行号)

> L1: # FEMis — A practical CAE playbook for engineers and AI coding agents
> L36: `SKILL.md` routes the agent by situation (*new assembly*, *modifying an existing model*, or
> L108: `femis` does not run solvers itself. Pair it with whichever CLI, API, or MCP server matches your stack

## 星数曲线

```mermaid
xychart-beta
    title "test1card/femis-skill 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7 --> 48
    line [10, 11, 13, 24, 35, 36, 37, 39, 44, 45]
```

2026-12-02 10 → 2027-01-01 45（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8bb3d2661a27` · [字段定义](../../DATASET.md)*
