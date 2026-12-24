# eshwarvijay/agent-architecture

⭐ 10 · 推送 2026-12-21 · [GitHub](https://github.com/eshwarvijay/agent-architecture) · 个人维护

**让 Claude 按模式目录设计 AI agent 的技能包**

以 Claude Code skill 形式分发的知识参考：将 Antonio Gulli《Agentic Design Patterns》提炼为 21 个 agent 设计模式的概念目录，仅含概念不含代码。通过 /plugin 一键安装或 clone 后软链到 ~/.claude/skills 加载；加载后按需在上下文中调取模式索引与详情，支持框架无关的选型、组合设计与架构压力测试。也可用任意助手直接读取 markdown 文件使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个 agent 设计模式按 Foundations/State/Robustness/Advanced 四组组织
- 模式与框架解耦，明确排除代码，适用于任意技术栈
- 以 Claude Code skill 形式加载，按问题调取模式索引与详情
- 另附 prompting 技巧、框架概览、附录与术语表

## 适用场景

- 设计阶段为 agent 选择需要的模式集合及权衡
- 让 Claude 审查既有 agent 架构缺哪些保障机制
- 了解 Routing 与 Planning 等模式间的区别与组合方式

## 场景标签

 · 领域:AI agent 开发/知识参考

## 证据(README 行号)

> L14: This skill gives Claude a structured, battle-tested body of knowledge — the **21
> L27: them at Claude's fingertips, as **concepts you can apply in any framework**
> L122: *Distilled from Antonio Gulli, “Agentic Design Patterns” (2025) — concepts only, a

## 星数曲线

```mermaid
xychart-beta
    title "eshwarvijay/agent-architecture 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-13 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `acccd4dff22d` · [字段定义](../../DATASET.md)*
