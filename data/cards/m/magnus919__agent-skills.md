# magnus919/agent-skills

⭐ 256 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/magnus919/agent-skills) · 个人维护

**为 Hermes 等 agent 框架提供的技能集合：可复用工作流与知识包**

按照 Agent Skills 开放格式组织的技能目录，收录软件交付、架构决策、产品探索、AI 治理、运营经济、多智能体协作等领域的技能包，任何支持该标准的 agent 框架均可使用。仓库按任务场景提供路由表（如代码评审、系统化调试、ADR 编写、迁移规划），并给出选择性安装示例与全量目录安装方式；部分技能附有边界声明，说明各自不覆盖的职责。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 遵循 Agent Skills 开放格式，兼容支持该标准的任意 agent 框架
- 按任务路由表组织技能，覆盖交付、架构、治理、运营等场景
- 包含 agent-council 等 pip 安装的技能包（基于 PydanticAI + PydanticGraph）
- 技能附边界声明，划分与相邻技能的职责归属

## 适用场景

- 为支持 Agent Skills 标准的框架按需挑选工作流技能
- 建立团队的 AI 治理与 agent 运营流程
- 用结构化多智能体辩论辅助决策

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A collection of AI agent skills — reusable workflows, protocols, and knowledge packs for agentic systems. Skills fol
> L7: The project is also where I codify practical patterns for making agents more capable, governable, observable, and tr

## 星数曲线

```mermaid
xychart-beta
    title "magnus919/agent-skills 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 197 --> 261
    line [202, 203, 204, 205, 206, 208, 211, 212, 213, 214, 217, 220, 236, 242, 245, 248, 251, 252, 253, 254, 256, 256]
```

2026-12-02 202 → 2026-12-31 256（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `ab3709a2951f` · [字段定义](../../DATASET.md)*
