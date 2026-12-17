# zubricks/make-it-payload

⭐ 13 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/zubricks/make-it-payload) · 组织维护

**帮助 AI agent 按 Payload 3/4 原生模式开发的技能包**

面向 Payload 3.x 与 4.x 项目的 Agent Skill：供支持技能机制的 agent（如 Codex）在构建新功能、扩展现有功能或审查既有代码时调用。包含 build、review、remediation 三种模式，分别用于先检查 Payload 原生能力再实现、带源码位置输出发现、在保持既有行为前提下做本地修改。提供版本特定的组件与集成指引，并附带针对 3.94.2 与 4.0.0-beta.12 的可复现 API/类型检查与评测用例；不独立授权提交、发布或框架升级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- build/review/remediation 三种工作模式
- 覆盖布局导航、表单编辑器、无障碍与 Payload 集成等检查项
- 针对 Payload 3.94.2 与 4.0.0-beta.12 的可复现 API/类型检查与评测用例
- 通过 Skills CLI 安装，无需 npm 包或构建步骤

## 适用场景

- 让 agent 从零构建符合 Payload 原生模式的后台功能
- 审查现有 Payload 插件是否符合原生组件与集成规范
- 在不破坏既有行为的前提下让 agent 修复集成问题

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: An Agent Skill for **Payload 3 and 4** that helps agents build with the components, patterns, and behavior Payload a
> L51: **Build mode** checks what Payload provides before implementation and uses suitable native components and integrati

## 星数曲线

```mermaid
xychart-beta
    title "zubricks/make-it-payload 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 5 --> 15
    line [6, 8, 9, 10, 11, 12, 13, 14, 13, 13]
```

2026-12-04 6 → 2026-12-17 13（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `9c52ac00b0da` · [字段定义](../../DATASET.md)*
