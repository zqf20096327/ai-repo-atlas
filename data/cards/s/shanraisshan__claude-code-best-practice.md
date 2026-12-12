# shanraisshan/claude-code-best-practice

⭐ 69,834 · HTML · MIT · 推送 2026-12-12 · [GitHub](https://github.com/shanraisshan/claude-code-best-practice) · [官网](https://linkedin.com/in/shanraisshan) · 个人维护

**给 Claude Code 使用者的最佳实践与工作流编目**

汇总 Claude Code 的功能清单（Subagents/Commands/Skills/Hooks/MCP/Plugins/Memory 等）及其配置文件位置，整理编排工作流（Command→Agent→Skill 模式）、十余个社区开发工作流、跨模型协作机制（Plugin/MCP/Router 三种方式）、技能与子代理仓库列表，以及 84 条来源标注的使用技巧（提示、规划、上下文管理等）。内容以清单和表格形式组织，标注各条目的来源链接。面向使用 Claude Code 进行开发工作的工程师。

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

- Claude Code 功能清单与对应配置文件位置（.claude/ 目录结构）
- Command→Agent→Skill 编排工作流及实现细节链接
- 跨模型协作三种机制：Plugin、MCP、Router
- 84 条标注来源的提示/规划/上下文管理技巧

## 适用场景

- 配置 Claude Code 的子代理、命令与技能目录结构
- 参考社区工作流组织计划-实现-评审的开发流程
- 通过路由或 MCP 让 Claude Code 调用其他模型
- 学习上下文管理与会话控制的使用技巧

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L20: ## 🧠 CONCEPTS
> L100: All major workflows converge on the same architectural pattern: **Research → Plan → Execute → Review → Ship**
> L178: ## 💡 TIPS AND TRICKS (84)

## 星数曲线

```mermaid
xychart-beta
    title "shanraisshan/claude-code-best-practice 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 68961 --> 69894
    line [69038, 69059, 69081, 69114, 69167, 69210, 69232, 69266, 69290, 69315, 69362, 69411, 69442, 69463, 69474, 69510, 69557, 69607, 69634, 69657, 69677, 69708, 69735, 69790, 69817]
```

2026-11-13 69,038 → 2026-12-12 69,817（+779）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f6a366769e22` · [字段定义](../../DATASET.md)*
