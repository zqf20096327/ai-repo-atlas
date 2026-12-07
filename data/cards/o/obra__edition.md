# obra/edition

⭐ 48 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/obra/edition) · 个人维护

**自托管 RSS/Atom 阅读器：AI 聚类新闻故事并生成中立简报**

单用户自托管的 RSS/Atom 阅读器，定位为注意力防火墙。核心机制：将同一事件的多源报道聚类为一张故事卡并生成中立多源简报；支持自动发现主题和用自然语言 prompt 定义主题流；基于阅读反馈做排序升降但不隐藏时间线。技术栈为单个 Go 二进制加内嵌 React/TypeScript 前端，后端 PostgreSQL 17 + pgvector。AI 功能通过 LunaRoute 网关调用 embedding、决策和生成模型，未配置 API key 时 AI 任务暂停、基础阅读功能仍可用。提供 Docker Compose 部署和 FreshRSS 数据迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多源报道聚类为故事卡并生成中立简报
- 自然语言 prompt 定义主题流并持续分类新文章
- pgvector 支持多维度 embedding，阅读反馈驱动排序
- FreshRSS SQLite 数据库一键迁移（含已读状态与收藏）

## 适用场景

- 自托管聚合多来源新闻并减少重复阅读
- 按自定义主题流追踪感兴趣的内容方向
- 从 FreshRSS 迁移多年订阅和历史文章

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Edition is a fast, self-hosted, single-user RSS and Atom feed reader designed as an attention firewall. It groups co
> L47: - **AI pipeline:** Uses LunaRoute (`https://gw.lunaroute.com/v1`) for embeddings (`/v1/embeddings`), fast calibrate

## 星数曲线

```mermaid
xychart-beta
    title "obra/edition 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 0 --> 52
    line [4, 6, 11, 13, 36, 48]
```

2026-11-29 4 → 2026-12-07 48（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `73e8f289caef` · [字段定义](../../DATASET.md)*
