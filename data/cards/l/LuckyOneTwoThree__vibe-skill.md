# LuckyOneTwoThree/vibe-skill

⭐ 39 · JavaScript · MIT · 推送 2026-11-04 · [GitHub](https://github.com/LuckyOneTwoThree/vibe-skill) · [官网](https://luckyonetwothree.github.io/all-skill-html/) · 个人维护 · 中文 README

**覆盖产品全生命周期的 AI Agent Skills 方法论集合**

将软件产品从 0 到 1 的全生命周期方法论结构化为 131 个 AI Agent Skill，按 PM（110）、UI（9）、Backend（10）、跨领域协调（2）四大领域组织，每个 Skill 为独立 SKILL.md 文件，通过编排器调度子 Skill 并在阶段卡口等待人类审批。兼容 Trae / Claude Code 的 Agent Skills 开放标准，提供 npm 脚本执行的可编排协议（pipeline JSON、schema 校验、审批命令）及跨领域数据契约（PRD、OpenAPI 契约、设计令牌等）。部署方式为将 Skill 文件夹扁平复制到 .trae/skills/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 131 个 Skill 覆盖产品探索、战略、设计、度量、增长、项目管理全周期
- 编排器在阶段卡口暂停等待人类审批，人机协作分界设计
- 跨领域通过 PRD、OpenAPI 契约、设计令牌等数据契约衔接
- 提供 npm 可执行编排：JSON pipeline、schema 校验与审批命令

## 适用场景

- 用 AI Agent 按方法论 pipeline 做市场竞品分析与需求洞察
- 从 PRD 驱动 UI 页面生成与后端 API 设计的全流程产品构建
- 上线后用 Skill 做数据分析、A/B 实验与增长运营

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L27: 将软件产品从 **0 到 1 的全生命周期方法论**，提取为 **131 个源 AI Agent Skill**，覆盖四大领域：
> L36: 兼容 Trae / Claude Code 的 Agent Skills 开放标准。每个 Skill 是一个可独立执行的方法论 Pipeline，编排器（Orchestrator）负责调度子 Skill 的执行顺序和阶段卡口。四大
> L174: > **Skill 提取规则**：只有标记 ✅ 的目录下包含可部署的 Skill 文件。每个 Skill 的最小单元是 `{skill-name}/SKILL.md`，部署时只需将最内层的 `{skill-name}/` 文件夹

## 星数曲线

```mermaid
xychart-beta
    title "LuckyOneTwoThree/vibe-skill 星数(近 7 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-27", "2026-12-09", "2026-12-10"]
    y-axis "stars" 33 --> 40
    line [34, 35, 36, 37, 38, 39, 39]
```

2026-11-11 34 → 2026-12-10 39（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4d2e21abcc5d` · [字段定义](../../DATASET.md)*
