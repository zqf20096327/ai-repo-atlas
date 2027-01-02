# Drix10/ai-resources

⭐ 145 · JavaScript · CC-BY-4.0 · 推送 2027-01-01 · [GitHub](https://github.com/Drix10/ai-resources) · [官网](https://blogs.drix10.com) · 个人维护

**为开发者和 agent 提供按日更新的 AI 资讯简报存档**

一个开放的 AI 新闻存档：每日流水线读取人工挑选的 X 列表，覆盖 41 个类别，每条强帖生成一篇简报，并通过事实门校验数字、版本与名称是否出自原文，未通过即拒收。自 2024 年 11 月起累计 100,000+ 篇带日期的简报，以纯 Markdown 存放，采用 CC BY 4.0 许可。提供 MCP server（npm 包）与 Agent Skill，支持 search_briefings、latest、timeline、trending 等查询工具，Claude Code、Cursor、VS Code、Windsurf、Claude Desktop 的接入说明在 USE-WITH-AI.md。流水线与博客代码同仓 MIT 许可，可自行运行；旧简报（2024 至 2026 年中）无来源链接。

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

- 41 个类别、100,000+ 篇带日期简报，事实门校验后才入库
- MCP server 提供 9 个查询工具，结果附带来源链接
- git clone 可整体获取全部内容用于 RAG、评测或离线索引
- 流水线与博客代码以 MIT 许可同仓发布

## 适用场景

- 让 Claude 或 Cursor 等客户端查询最新 AI 发布与融资信息
- 把简报存档用作 RAG、评测或离线索引的数据源
- 按主题订阅 RSS 跟踪特定领域的 AI 动态

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L14: An open archive of AI news. A pipeline reads hand-picked X lists for 41 categories every day, writes one short brie
> L64:  The pipeline: read hand-picked X lists for 41 categories, write one briefing per strong post, check it against the
> L88: **12,088 digests in 41 categories.** Each row links the folder, then its newest briefing.

## 星数曲线

```mermaid
xychart-beta
    title "Drix10/ai-resources 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2027-01-02"]
    y-axis "stars" 134 --> 146
    line [135, 136, 138, 139, 141, 143, 144, 145, 145]
```

2026-12-04 135 → 2027-01-02 145（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6b7206da2aea` · [字段定义](../../DATASET.md)*
