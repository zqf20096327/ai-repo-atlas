# test1card/femis-skill

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/test1card/femis-skill) · [官网](https://github.com/test1card/femis-skill) · 个人维护

**面向工程师与 AI agent 的 FEM/CAE 治理技能包**

以 SKILL.md 加参考文档与零依赖 Python 脚本形式发布的 Agent Skill，用于在 FEM/CAE 仿真流程中约束 agent 行为：按新建装配、修改模型、审阅结果三类入口路由，执行求解前材料/边界条件核对、网格无关性 GCI 计算、单位与力平衡检查、DIAGNOSTIC/QUALIFIED 两态结论标注等五步验证。本身不运行求解器，需搭配 Ansys、Abaqus、OpenFOAM 等求解器的 CLI、API 或 MCP 服务使用。支持 OpenAI Codex、Claude Code 等多种 agent 宿主。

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

- 6 个 stdlib 工程计算器（gci.py、yplus.py、units_check.py 等）与 86 个测试函数
- SKILL.md 按 3 类情境路由，5 步结果可信度检查与两态结论语言
- 30 个按需加载的领域/求解器参考文档
- 31 个冻结离线评测用例与中立 JSON 评分器

## 适用场景

- 为有限元仿真报告做网格无关性 GCI 校验并给出 WARN/PASS 判定
- 在 Ansys/CalculiX 等 agent 会话中强制执行求解前核对清单
- 审阅既有仿真结果时区分 DIAGNOSTIC 与 QUALIFIED 结论

## 场景标签

 · 领域:工程仿真/CAE 治理

## 证据(README 行号)

> L1: # FEMis — A practical CAE playbook for engineers and AI coding agents
> L20: `SKILL.md` routes the agent by situation (*new assembly*, *modifying an existing model*, or
> L128: |`references/` (`references_index.json`)|**30** domain & solver field-note files loaded on demand (structural/nonl

## 星数曲线

```mermaid
xychart-beta
    title "test1card/femis-skill 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-24"]
    y-axis "stars" 8 --> 38
    line [10, 11, 13, 24, 35, 36, 36]
```

2026-11-25 10 → 2026-12-24 36（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7492cc5273f2` · [字段定义](../../DATASET.md)*
