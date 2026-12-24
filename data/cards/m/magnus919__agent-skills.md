# magnus919/agent-skills

⭐ 252 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/magnus919/agent-skills) · 个人维护

**为 Hermes 等智能体框架提供可复用技能包的开源格式合集**

按 Agent Skills 开放格式组织的 AI 智能体技能合集，内容为可复用的工作流、协议与知识包，兼容任何支持该标准的智能体框架。技能覆盖软件交付、架构决策、调试、敏捷团队、AI 治理、运营经济、多智能体协作等场景，并按任务类型提供路由表（如 code-review、systematic-debugging、ai-governance）。作者同时在此沉淀评估、生产运维与治理方面的实践模式；每个技能条目注明适用边界与不应使用的场景。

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

- 技能遵循 Agent Skills 开放格式，兼容支持该标准的任意框架
- 按任务决策路由表组织技能入口，覆盖交付、架构、治理等场景
- 包含多智能体辩论技能 agent-council（pip 安装的 PydanticAI 包）
- 每条技能声明适用边界与排除场景

## 适用场景

- 为支持 Agent Skills 格式的智能体框架补充工作流技能
- 为团队引入 AI 治理与运营经济评估流程
- 通过 agent-council 组建多智能体辩论面板

## 场景标签

`多智能体` `代码审查` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L5: A collection of AI agent skills — reusable workflows, protocols, and knowledge packs for agentic systems. Skills fol
> L13: Start with the decision or job you have. These are links to existing skills, not
> L92: Reference for the Agent Skills open format itself — directory structure, frontmatter schema, naming conventions, an

## 星数曲线

```mermaid
xychart-beta
    title "magnus919/agent-skills 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 178 --> 258
    line [184, 191, 195, 196, 197, 198, 202, 203, 204, 205, 206, 208, 211, 212, 213, 214, 217, 220, 236, 242, 245, 248, 251, 252]
```

2026-11-25 184 → 2026-12-24 252（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `6d644c004a09` · [字段定义](../../DATASET.md)*
