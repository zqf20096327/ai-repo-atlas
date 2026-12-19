# shanraisshan/claude-code-best-practice

⭐ 73,310 · HTML · MIT · 推送 2026-12-18 · [GitHub](https://github.com/shanraisshan/claude-code-best-practice) · [官网](https://linkedin.com/in/shanraisshan) · 个人维护

**面向 Claude Code 用户的最佳实践与工作流编目清单**

收录 Claude Code 的特性说明与最佳实践：以表格整理 Subagents、Commands、Skills、Hooks、MCP、Memory 等特性的文件位置与文档来源；汇总社区开发工作流（Research→Plan→Execute→Review→Ship 模式及 13 个工作流仓库）、跨模型协作机制（Plugin/MCP/Router 三种方式）、Skill 与 Agent 收集清单，以及 84 条来自 Boris Cherny 等人的提示词与上下文管理技巧。使用方式为在 Claude Code 中运行 /weather-orchestrator 等命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 0,5 位贡献者
- 涨星:近 1 天 **+44**(自 20261016 起算)
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 按特性表格化整理 Claude Code 配置文件位置与文档链接
- 汇总 13 个社区开发工作流方法论及其步骤链
- 列出跨模型协作的三种机制：Plugin、MCP、Router
- 84 条提示词、规划与上下文管理技巧，标注来源

## 适用场景

- 查找某项 Claude Code 功能的配置位置与官方文档
- 为团队挑选合适的 agentic 开发工作流方法论
- 了解如何让 Claude Code 配合其他模型使用
- 学习提示词与上下文窗口管理的实践技巧

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L22: |Feature|Location|Description|
> L102: All major workflows converge on the same architectural pattern: **Research → Plan → Execute → Review → Ship**
> L133: Use Claude Code together with other models — Codex, Gemini, GPT, Kimi, DeepSeek, local — via three mechanisms:

## 星数曲线

```mermaid
xychart-beta
    title "shanraisshan/claude-code-best-practice 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 68825 --> 73717
    line [69232, 69266, 69290, 69315, 69362, 69411, 69442, 69463, 69474, 69510, 69557, 69607, 69634, 69657, 69677, 69708, 69735, 69790, 69817, 69834, 69846, 69865, 69910, 70559, 72257, 73310]
```

2026-11-20 69,232 → 2026-12-19 73,310（+4,078）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c9157f0d9035` · [字段定义](../../DATASET.md)*
