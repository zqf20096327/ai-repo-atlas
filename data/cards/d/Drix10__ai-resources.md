# Drix10/ai-resources

⭐ 145 · JavaScript · CC-BY-4.0 · 推送 2026-12-22 · [GitHub](https://github.com/Drix10/ai-resources) · [官网](https://blogs.drix10.com) · 个人维护

**面向 AI 使用者的 10 万+ 条 AI 新闻简报档案与 MCP 数据源**

一个开放的 AI 新闻档案库：流水线每日读取人工挑选的 X 列表，覆盖 41 个类别，每篇强相关帖子生成一条简报，2024 年 11 月以来累计 100,000+ 条，纯 Markdown 格式、CC BY 4.0 许可。内置事实门校验机制，退回源帖中不存在数字、版本或名称的草稿，每条简报附源帖链接。提供 MCP 服务器（npm 包）与 Agent Skill，供 Claude Code、Cursor、VS Code 等客户端检索，另有 JSON API、llms.txt、RSS 与 Hugging Face 数据集形态。流水线与博客代码以 MIT 许可同仓发布，作者为个人维护者。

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

- 100,000+ 条简报覆盖 41 个类别，纯 Markdown、CC BY 4.0
- 事实门机制：退回源帖中无依据的数字/版本/名称，结果附源帖链接
- MCP 服务器提供 9 个检索工具（search_briefings/latest/timeline/trending 等）
- 流水线与博客代码 MIT 许可在同仓，可自建副本

## 适用场景

- 让 AI agent 检索最新 AI 模型与产品发布动态
- 为 RAG、评测或离线索引克隆全量档案
- 订阅单一主题 RSS 跟踪特定领域
- 引用为研究数据源（提供 CITATION.cff）

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L14: An open archive of AI news. A pipeline reads hand-picked X lists for 41 categories every day, writes one short brie
> L50: |`search_briefings(query, category?, limit?, since?, until?, source?, page?)`|Keyword search, newest first. All wor
> L64:  The pipeline: read hand-picked X lists for 41 categories, write one briefing per strong post, check it against the

## 星数曲线

```mermaid
xychart-beta
    title "Drix10/ai-resources 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 132 --> 146
    line [133, 134, 135, 136, 138, 139, 141, 143, 144, 145]
```

2026-11-24 133 → 2026-12-23 145（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5c2b9554a1e1` · [字段定义](../../DATASET.md)*
