# Drix10/ai-resources

⭐ 139 · JavaScript · CC-BY-4.0 · 推送 2026-12-17 · [GitHub](https://github.com/Drix10/ai-resources) · [官网](https://blogs.drix10.com) · 个人维护

**面向 AI 从业者的 10 万+ 条 AI 资讯简报存档，41 类可检索**

一个开放 AI 新闻存档：每日流水线读取人工挑选的 X 列表，为 41 个类别各写入一条简短简报，并通过事实门（fact gate）核对数字、版本与名称是否来自原帖，被拒简报不予收录。自 2024 年 11 月起累积 100,000+ 条带日期简报，纯 Markdown，CC BY 4.0 许可。提供 npm 上的 MCP 服务器（search_briefings 等 6 个工具）、Agent Skill、JSON API、llms.txt、RSS 及 Hugging Face 数据集，供 Claude Code、Cursor、VS Code 等 agent 客户端接入。流水线与博客代码在本仓库内以 MIT 许可开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100,000+ 条带日期简报，41 个类别，纯 Markdown，CC BY 4.0
- 事实门机制：数字/版本/名称不在原帖中的草稿被退回
- MCP 服务器提供 6 个检索工具，结果末尾附来源链接保持可引用
- SIGNALS.md 每日统计哪些名字的覆盖率高于常态

## 适用场景

- 让 agent 客户端检索某公司/实验室近期发布了什么
- 取整个存档做 RAG、评测或离线索引
- 按主题订阅 RSS 跟踪单一类别的 AI 动态

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L14: An open archive of AI news. A pipeline reads hand-picked X lists for 41 categories every day, writes one short brie
> L42:  An agent with the ai-resources MCP server answers what shipped with Nano Banana 3 this week: one search_briefings 

## 星数曲线

```mermaid
xychart-beta
    title "Drix10/ai-resources 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-18"]
    y-axis "stars" 132 --> 140
    line [133, 134, 135, 136, 138, 139, 139]
```

2026-11-19 133 → 2026-12-18 139（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ff4121c5e989` · [字段定义](../../DATASET.md)*
