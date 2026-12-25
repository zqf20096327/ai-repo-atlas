# alvintnw/news-intelligence-digest

⭐ 13 · MIT · 推送 2026-10-15 · [GitHub](https://github.com/alvintnw/news-intelligence-digest) · 个人维护

**n8n 新闻聚合工作流：去重聚类+主题评分+每日 Telegram 摘要**

一个 n8n 工作流，每 2 小时抓取 RSS/Atom 源，通过 URL 规范化去重，按标题词集与 Jaccard 相似度将多来源同一报道聚类，按用户自定义主题关键词与权重打分，并每日 07:30 向 Telegram 推送按主题分组的前 12 条摘要，每条由小型 Claude 模型生成两句话总结且每次运行上限 15 条。存储使用 PostgreSQL，包含源健康告警（连续失败 5 次触发一次 Telegram 通知）、Telegram 命令管理源与主题，以及 SSRF 防护与命令白名单等安全机制。无 Anthropic key 时可跳过总结分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- URL 规范化去重 + 标题词集聚类（Jaccard ≥0.6、共享 ≥3 词）
- LLM 用量有硬性上限：每次运行最多 15 条总结，默认 claude-haiku 小模型
- PostgreSQL 存储，含 feed 健康状态机与告警
- Telegram 命令 /addfeed /feeds /follow 远程管理源与主题

## 适用场景

- 订阅大量 RSS 源但不重复阅读同一报道
- 按自定义主题关键词筛选并排序每日新闻
- 通过 Telegram 机器人接收并管理新闻摘要

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: > Follow dozens of RSS and Atom feeds, see each story **once** even when five sites cover it, rank it against the to
> L21: |**Summarize**|Only the first article of each relevant cluster is summarized by a small Claude model: at most 15 pe
> L75: - n8n 1.x

## 星数曲线

```mermaid
xychart-beta
    title "alvintnw/news-intelligence-digest 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 13, 13]
```

2026-12-09 10 → 2026-12-25 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0f495c190257` · [字段定义](../../DATASET.md)*
