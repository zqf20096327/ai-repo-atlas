# glidea/zenfeed

⭐ 1,722 · Go · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/glidea/zenfeed) · [官网](https://zenfeed.xyz) · 个人维护 · 中文 README

**面向 RSS 用户的 AI 信息中枢：筛选、总结、监控订阅内容**

zenfeed 将 RSS 订阅与 LLM 处理结合：提供智能 RSS 阅读器（配合 zenfeed-web）、每日定时 AI 简报、指定事件的监控与通知，以及基于订阅源的语义搜索/问答。内容管道借鉴 Prometheus Relabeling 思路，将每篇文章抽象为标签集，可通过自定义 Prompt 在管道节点做评分、分类、摘要、过滤，再进行查询、路由与通知。提供 Query API、RSS 导出 API、Notify Webhook 与声明式 YAML 配置；可作为 RSSHub 的 MCP Server。数据默认只存储 8 天，采用 AGPLv3，无认证机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI RSS 阅读器、每日简报、事件监控与通知
- 类 Prometheus Relabeling 的标签化内容处理管道，自定义 Prompt 评分/分类/过滤
- 开放 Query API、RSS 导出 API、Notify Webhook 与声明式 YAML 配置
- 可作为 RSSHub 的 MCP Server（默认地址 localhost:1301/sse）

## 适用场景

- 聚合多个 RSS 订阅源并由 AI 总结、生成每日简报
- 持续追踪指定事件并接收通知
- 基于自定义可信订阅源做个人搜索/问答
- 通过管道配置对文章自动评分、分类并路由通知

## 场景标签

`语义搜索` `文档问答` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: zenfeed 是你的 AI 信息中枢 。它既是 智能 RSS 阅读器 ，也是实时 "新闻"知识库 ，更能成为帮你时刻关注"指定事件"，并呈递 分析报告 的私人秘书。
> L92: * **管道化处理机制**: 类似 Prometheus 的 Relabeling，zenfeed 将每篇内容抽象为标签集，你可以在管道的每个节点，通过自定义 Prompt 对标签进行处理（评分、分类、摘要、过滤等）。
> L111: > zenfeed 默认使用 硅基流动 提供的模型服务。

## 星数曲线

```mermaid
xychart-beta
    title "glidea/zenfeed 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1720 --> 1725
    line [1722, 1723, 1724, 1722, 1723, 1722, 1723, 1722, 1721, 1722, 1722]
```

2026-11-21 1,722 → 2026-12-20 1,722（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `06d0c30c3b8a` · [字段定义](../../DATASET.md)*
