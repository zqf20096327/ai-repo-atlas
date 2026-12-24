# Drix10/ai-resources

⭐ 145 · JavaScript · CC-BY-4.0 · 推送 2026-12-23 · [GitHub](https://github.com/Drix10/ai-resources) · [官网](https://blogs.drix10.com) · 个人维护

**给开发者的 AI 新闻事实核查简报档案：10 万+条，41 类**

每日流水线读取人工挑选的 X 列表，为强帖生成一条短简报，并经事实门（fact gate）核对数字、版本、名称是否出现在源帖，不匹配即拒绝入库；自 2024 年 11 月起以纯 Markdown 累积 100,000+ 条带日期简报，CC BY 4.0 许可。提供 MCP 服务器与 Agent Skill 接入 Claude Code、Cursor、VS Code、Windsurf、Claude Desktop 等客户端，另可通过 git clone 整库用于 RAG、评测或离线索引，也提供博客阅读、RSS、JSON API、llms.txt 与 Hugging Face 数据集形式。流水线与博客代码在本仓库中，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日流水线生成简报并经事实门核查数字、版本、名称
- 10 个 MCP 工具（search_briefings/latest/timeline/trending 等）供 agent 检索
- 每条结果附源帖链接与 CC BY 4.0 数据声明
- 41 个分类共 11,973 个 digest，另附 SIGNALS.md 每日信号统计

## 适用场景

- 让 Claude Code 或 Cursor 的 agent 检索最新 AI 发布与融资简报
- 整库克隆后用于 RAG、评测或离线索引
- 通过 RSS 订阅单个主题的简报更新
- 引用该档案作为研究数据源（附 CITATION.cff）

## 场景标签

`模型评测` `RAG` `精选清单` · 领域:评测与运维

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0c06286e719a` · [字段定义](../../DATASET.md)*
