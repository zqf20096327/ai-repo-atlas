# Drix10/ai-resources

⭐ 144 · JavaScript · CC-BY-4.0 · 推送 2026-12-21 · [GitHub](https://github.com/Drix10/ai-resources) · [官网](https://blogs.drix10.com) · 个人维护

**为 AI 从业者提供 10 万条事实核验的 AI 动态简报档案**

每日从人工挑选的 X 列表抓取 41 个类别的帖子，为每个强信号帖子生成一条简短简报，并通过事实门校验数字、版本与名称是否出自原文，未通过即拒绝。2024 年 11 月以来累计 100,000+ 条带日期的 Markdown 简报，CC BY 4.0 许可。提供 MCP server（npm 包）、Agent Skill、JSON API、llms.txt、RSS 与 Hugging Face 数据集，供 Claude Code、Cursor、VS Code 等 agent 客户端检索。简报为机器生成，作者提示需核对原文链接。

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

- 100,000+ 条简报按 41 个类别组织，逐条附来源链接
- 事实门机制：数字/单位/版本/名称不在源帖中即打回草稿
- 提供 6 个 MCP 工具（search_briefings/latest/trending 等），无需 key 或账号
- 流水线与博客代码以 MIT 许可随仓库发布，可用自己的列表运行副本

## 适用场景

- 让 agent 检索某公司或模型本周发布了什么并附带可引用来源
- 把整个档案 git clone 下来做 RAG、评测或离线索引
- 按订阅单一类别的 RSS 跟踪特定 AI 领域动态
- 查看 SIGNALS.md 了解哪些名字本周声量高于常态

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L14: An open archive of AI news. A pipeline reads hand-picked X lists for 41 categories every day, writes one short brie
> L61:  The pipeline: read hand-picked X lists for 41 categories, write one briefing per strong post, check it against the

## 星数曲线

```mermaid
xychart-beta
    title "Drix10/ai-resources 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 132 --> 145
    line [133, 134, 135, 136, 138, 139, 141, 143, 144]
```

2026-11-23 133 → 2026-12-22 144（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `15c010349fd0` · [字段定义](../../DATASET.md)*
