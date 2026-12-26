# test1card/femis-skill

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/test1card/femis-skill) · [官网](https://github.com/test1card/femis-skill) · 个人维护

**面向工程师与 AI agent 的 CAE/FEM 治理技能包**

以 SKILL.md 为路由的 Agent Skill，将 FEM/CAE 工作流知识（材料与边界条件核对、冒烟测试、五项结果检查、GCI 网格无关性、DIAGNOSTIC/QUALIFIED 两态声明规范）注入编码 agent。配套 7 个零依赖 Python stdlib 计算器、30 个领域参考文件、95 个测试函数与 40 个冻结离线评测用例。本身不运行求解器，需配合 Ansys、Abaqus、OpenFOAM 等求解器的 CLI/API/MCP；已测试的宿主仅为其子集，未测试宿主标注为原则上兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个 stdlib-only Python 计算器（GCI、y+、单位/力平衡、雨流、MAC 等），95 个测试函数
- 30 个按需加载的求解器与领域 field-note 参考文件
- 五项结果检查与 DIAGNOSTIC/QUALIFIED 两态声明规范
- 40 个冻结离线路由/决策评测用例与 JSON 评分器

## 适用场景

- 让 Claude Code 或 Codex 按验证与确认（V&V）规范执行 FEM 仿真任务
- 对网格无关性做 GCI 计算并决定结论能否标记为 QUALIFIED
- 在 Ansys/Abaqus/CalculiX 等求解器工作流中固化前处理与结果核查流程
- 用只读审阅线程独立复核关键仿真声明

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L1: # FEMis — A practical CAE playbook for engineers and AI coding agents
> L65: Install into your agent's skill directory via the `skills` CLI (keeps `SKILL.md`, `references/`, `scripts/`,
> L92: `femis` does not run solvers itself. Pair it with whichever CLI, API, or MCP server matches your stack

## 星数曲线

```mermaid
xychart-beta
    title "test1card/femis-skill 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 39
    line [10, 11, 13, 24, 35, 36, 37, 37]
```

2026-11-27 10 → 2026-12-26 37（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `87b26273c46f` · [字段定义](../../DATASET.md)*
