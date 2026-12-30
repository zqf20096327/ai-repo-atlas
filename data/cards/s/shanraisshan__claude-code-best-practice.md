# shanraisshan/claude-code-best-practice

⭐ 76,897 · HTML · MIT · 推送 2026-12-29 · [GitHub](https://github.com/shanraisshan/claude-code-best-practice) · [官网](https://linkedin.com/in/shanraisshan) · 个人维护

**Claude Code 最佳实践与工作流编目仓库，面向 agentic 编码用户**

该仓库以清单形式整理 Claude Code 的使用资料：概念表（Subagents、Commands、Skills、Hooks、MCP、Memory、Sessions 等）给出对应的配置文件位置；提供 Command → Agent → Skill 编排工作流的实现与演示；汇总十余个开发工作流方法论（如 Matt Pocock Skills、Superpowers、BMAD-METHOD）及跨模型协作的三种机制（Plugin、MCP、Router）；另收录技能集合仓库、子代理集合仓库和 84 条来自 Boris Cherny 等人的使用技巧。以链接与表格为主，本身不含可安装软件。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 0,5 位贡献者
- 涨星:近 1 天 **+44**(自 20261016 起算)
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 概念到配置位置的映射表（agents/commands/skills/hooks/MCP/memory）
- Command → Agent → Skill 编排工作流及演示
- 跨模型协作三机制：Plugin、MCP、Router
- 84 条使用技巧按提示/规划/上下文等分类

## 适用场景

- 查找 Claude Code 各功能的官方配置位置与用法
- 为团队挑选一套 agentic 开发工作流方法论
- 将 Claude Code 与 Codex、Gemini 等其他模型配合使用
- 按类别查阅社区使用技巧

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # claude-code-best-practice
> L20: ## 🧠 CONCEPTS
> L102: All major workflows converge on the same architectural pattern: **Research → Plan → Execute → Review → Ship**

## 星数曲线

```mermaid
xychart-beta
    title "shanraisshan/claude-code-best-practice 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 68772 --> 77635
    line [69510, 69557, 69607, 69634, 69657, 69677, 69708, 69735, 69790, 69817, 69834, 69846, 69865, 69910, 70559, 72257, 73310, 74010, 74338, 74806, 75133, 75400, 75645, 75858, 76087, 76370, 76897]
```

2026-12-01 69,510 → 2026-12-30 76,897（+7,387）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `dcdf89ee85c4` · [字段定义](../../DATASET.md)*
