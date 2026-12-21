# test1card/femis-skill

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/test1card/femis-skill) · [官网](https://github.com/test1card/femis-skill) · 个人维护

**为 AI agent 提供 FEM/CAE 结果治理规则的文本化技能包**

以 SKILL.md + 参考文档 + 无依赖 Python 计算器构成的 Agent Skill，将 AI 编码 agent 约束为有纪律的有限元分析流程：强制 5 条工程硬规则、GCI 网格无关性计算、V&V 与 ASME/NAFEMS 方法层，并把运行状态区分为 DIAGNOSTIC 与 VERIFIED 两态；同时定义 headless 自动化与人工 GUI 操作的边界契约及 fail-closed 求解器 MCP 约束。本体是治理/决策层而非求解器驱动，需与 PyMAPDL、MCP server 等执行器搭配。面向使用 Claude Code/Codex 类 agent 做结构、热、CFD、电磁仿真的工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GCI 网格无关性计算器（scripts/gci.py）与 DIAGNOSTIC/VERIFIED 两态声明模型
- headless-vs-human 契约：明确 agent 可无人执行与必须由人完成的操作
- 无依赖 Python 3.10+ 标准库计算器（y+、单位、雨流、MAC/COMAC 等）
- 文本可移植：SKILL.md 可前置到任意可读 Markdown 的 agent 上下文

## 适用场景

- 让 Claude Code 类 agent 执行网格无关性研究时不引用未收敛的单网格结果
- 团队为 FEA 仿真声明建立统一的可信度审查与溯源流程
- 为 Ansys/Abaqus/OpenFOAM 等多求解器的自动化流程添加执行模式门禁

## 场景标签

 · 领域:工程仿真/CAE 治理

## 证据(README 行号)

> L8: > It is a **governance / decision layer, not a solver driver**. The entrypoint `SKILL.md` is plain instruction text 
> L22: An open **Agent Skill** (`SKILL.md` + `references/` + `scripts/`) that turns an AI coding agent into a disciplined
> L38: **How it fits.** femis is the *methodology / decision layer*, not a solver driver. Pair it with an executor (PyMAPD

## 星数曲线

```mermaid
xychart-beta
    title "test1card/femis-skill 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 8 --> 38
    line [10, 11, 13, 24, 35, 36, 36]
```

2026-11-22 10 → 2026-12-21 36（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4a721e6a8e66` · [字段定义](../../DATASET.md)*
