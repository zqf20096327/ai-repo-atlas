# microsoft/hve-core

⭐ 1,668 · PowerShell · MIT · 推送 2026-12-10 · [GitHub](https://github.com/microsoft/hve-core) · 组织维护

**为 GitHub Copilot 用户提供可复用的 Agent SDLC 工作流组件集**

微软发布的代理式软件开发生命周期（SDLC）框架，以 GitHub Copilot 的 agents、instructions、skills 插件形式分发，核心机制是上下文管理、治理与可复用的组织知识：将约 80 项标准、安全要求、合规流程与架构评审编码进工作流。提供 RPI（Research, Plan, Implement, Review）工作流、斜命令入口与 HVE Builder 技能用于自定义。README 声明其处于快速演进阶段、不保证向后兼容，建议作为模式与学习来源而非生产依赖。MIT 许可，部分技能内容遵循 CC BY-SA 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 agents/instructions/skills 插件形式接入 GitHub Copilot 与 Copilot CLI
- RPI 工作流（研究-计划-实施-评审）与斜命令技能入口
- 将约 80 项标准与合规流程编码进工程工作流
- 支持 VS Code 扩展与 plugin marketplace 多渠道分发

## 适用场景

- 团队统一采用带安全与合规标准的 AI 辅助开发流程
- 为现有项目添加研究、规划、实施、评审等专用 Copilot agent
- 把组织内部工程规范固化为可复用的 instructions 与 skills

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L26: HVE Core is a highly opinionated agentic software development lifecycle (SDLC) framework. Its core value lies in co
> L34: * Agents for specialized tasks such as research, planning, implementation, and review
> L49:    copilot plugin marketplace add microsoft/hve-core

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/hve-core 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1608 --> 1673
    line [1613, 1615, 1617, 1616, 1620, 1622, 1623, 1625, 1626, 1629, 1643, 1644, 1646, 1648, 1650, 1652, 1655, 1660, 1661, 1663, 1668, 1668]
```

2026-11-12 1,613 → 2026-12-11 1,668（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3ebabb9c39c3` · [字段定义](../../DATASET.md)*
