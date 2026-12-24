# Drix10/ai-resources

⭐ 145 · JavaScript · CC-BY-4.0 · 推送 2026-12-23 · [GitHub](https://github.com/Drix10/ai-resources) · [官网](https://blogs.drix10.com) · 个人维护

**给 AI 使用者与 agent 提供事实核查后的 AI 新闻简报档案**

由自动化流水线每日读取人工挑选的 X 列表，为 41 个类别的强帖子各写一篇简报，经事实门控（数字、版本、名称须与原文一致）后以 PR 提交；含 2024 年 11 月以来 100,000+ 篇 Markdown 简报，CC BY 4.0 许可。提供 MCP 服务器（npm 包）、Agent Skill、JSON API、llms.txt、RSS 与 Hugging Face 数据集接入方式；流水线与博客代码在仓库内以 MIT 提供。已知限制：机器生成的简报仍可能有误，2024 至 2026 年中期的旧简报无来源链接，覆盖范围取决于人工挑选的清单。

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

- 100,000+ 篇简报分 41 个类别，附原始帖子链接
- 事实门控：数字、单位、版本或名称缺失即退回草稿
- MCP 服务器提供 search_briefings/timeline/trending 等 10 个工具
- 仓库内置流水线与博客代码（MIT），可自建副本

## 适用场景

- 让 Claude Code/Cursor 等 agent 查询最新 AI 动态并获得可引用来源
- 为 RAG、评测或离线索引克隆整份档案
- 按公司或主题追踪模型与产品发布时间线
- 通过 RSS 订阅单一主题更新

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L14: An open archive of AI news. A pipeline reads hand-picked X lists for 41 categories every day, writes one short brie
> L64:  The pipeline: read hand-picked X lists for 41 categories, write one briefing per strong post, check it against the

## 星数曲线

```mermaid
xychart-beta
    title "Drix10/ai-resources 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 133 --> 146
    line [134, 135, 136, 138, 139, 141, 143, 144, 145, 145]
```

2026-11-25 134 → 2026-12-24 145（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8dee806efec9` · [字段定义](../../DATASET.md)*
