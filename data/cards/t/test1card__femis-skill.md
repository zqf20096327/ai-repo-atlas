# test1card/femis-skill

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/test1card/femis-skill) · [官网](https://github.com/test1card/femis-skill) · 个人维护

**面向工程师与 AI agent 的 FEM/CAE 治理 playbook 技能包**

以 Agent Skill 形式分发的 CAE 工作手册：SKILL.md 按三种情境（新装配体/改模型/审结果）路由 agent，执行五步流程——材料与边界条件核对表、冒烟测试与可视化检查点、依赖结果前的五项校验（单位/力平衡/QoI/GCI 网格无关性/物理合理性）、独立复核线程、DIAGNOSTIC/QUALIFIED 两态结论标注。附带 8 个零依赖 stdlib Python 计算器（120 个测试函数）、30 篇按需加载的领域笔记、40 个冻结评测用例。本包不运行求解器，需配合 Ansys/Abaqus/OpenFOAM 等 CLI、API 或 MCP server。Apache-2.0。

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

- GCI 网格无关性计算器，PASS/INCONCLUSIVE/REJECT/WARN 四级退出码
- 30 篇领域/solver 参考笔记按需加载，配 references_index.json 索引
- 40 个冻结离线评测用例（含 8 对 accept/withhold 对照）
- 支持 Claude Code、OpenAI Codex 等多 agent 宿主，纯 Markdown+stdlib 脚本

## 适用场景

- 让编码 agent 按规程完成有限元仿真前处理与核验
- 对仿真结果做网格无关性与 V&V 校验后再采信
- 在 Claude Code/Codex 中约束 CAE 结论的报告口径（DIAGNOSTIC vs QUALIFIED）

## 场景标签

 · 领域:工程仿真/CAE 治理

## 证据(README 行号)

> L1: # FEMis — A practical CAE playbook for engineers and AI coding agents
> L20: `SKILL.md` routes the agent by situation (*new assembly*, *modifying an existing model*, or
> L65: Install into your agent's skill directory via the `skills` CLI (keeps `SKILL.md`, `references/`, `scripts/`,

## 星数曲线

```mermaid
xychart-beta
    title "test1card/femis-skill 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-25", "2026-12-27"]
    y-axis "stars" 8 --> 39
    line [10, 11, 13, 24, 35, 36, 37, 37]
```

2026-11-28 10 → 2026-12-27 37（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `db822f7cd19e` · [字段定义](../../DATASET.md)*
