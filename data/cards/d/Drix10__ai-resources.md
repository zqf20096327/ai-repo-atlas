# Drix10/ai-resources

⭐ 139 · JavaScript · CC-BY-4.0 · 推送 2026-12-16 · [GitHub](https://github.com/Drix10/ai-resources) · [官网](https://blogs.drix10.com) · 个人维护

**面向 AI 用户的 AI 新闻简报档案：10 万+条可溯源简报**

每日读取人工筛选的 X 列表，按 41 个类别自动生成带日期的简报（Markdown，10 万+条），每条经事实门核验数字/版本/名称后附原文链接；旧简报无来源链接。通过 npm 上的 MCP server、Agent Skill、JSON API、RSS、博客与 Hugging Face 数据集供读取，也可 git clone 全量档案用于 RAG、评测或离线索引。管道与博客代码在仓库内以 MIT 许可提供，简报内容为 CC BY 4.0。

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

- 41 个类别、100,000+ 条带日期简报，每条新简报对照原文核验并附链接
- MCP server 提供 search_briefings/latest/trending 等 6 个工具，无需 key 或账号
- git clone 全量档案可用于 RAG、评测或离线索引
- SIGNALS.md 统计哪些名称本周覆盖度高于常规水平

## 适用场景

- 让 Claude Code、Cursor 等代理检索最新 AI 产品发布与融资数据
- 为 RAG 或评测构建离线 AI 新闻索引
- 按主题订阅 RSS 追踪某类 AI 资讯

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L14: An open archive of AI news. A pipeline reads hand-picked X lists for 41 categories every day, writes one short brie
> L61:  The pipeline: read hand-picked X lists for 41 categories, write one briefing per strong post, check it against the

## 星数曲线

```mermaid
xychart-beta
    title "Drix10/ai-resources 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-17"]
    y-axis "stars" 132 --> 140
    line [133, 134, 135, 136, 138, 139, 139]
```

2026-11-18 133 → 2026-12-17 139（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e46106c8cdc5` · [字段定义](../../DATASET.md)*
