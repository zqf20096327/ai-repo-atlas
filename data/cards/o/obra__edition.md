# obra/edition

⭐ 70 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/obra/edition) · 个人维护

**自托管单用户 RSS 阅读器，提供 AI 聚合简报**

单静态 Go 二进制、内嵌 React/TypeScript 前端、纯 Go SQLite（WAL+FTS5+进程内向量索引）的自托管 RSS/Atom 阅读器。核心功能：多源重复报道聚合为一条带引用的中立简报、按早/午/晚生成的日期化 Front Page、可自定义聚类 prompt 的主题流、Read It Later、Readability 全文提取、离线 PWA、OPML 导入导出与 FreshRSS 历史迁移。AI 部分经 LunaRoute 网关调用嵌入、判定与生成模型，未配置 API key 时 AI 功能暂停，基础阅读与稍后读不依赖 key。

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

- 多源重叠报道聚合成带内联引用的故事简报
- 自定义名称与聚类 prompt 的主题流，保存前可预览匹配
- OPML 2.0 导入导出与 FreshRSS SQLite 历史迁移
- 纯 Go SQLite 单文件存储，无外部数据库服务器

## 适用场景

- 订阅列表过多时把重复报道合并为一条简报阅读
- 自托管一个支持全文搜索与离线同步的 RSS 阅读器
- 从 FreshRSS 迁移现有订阅与已读历史
- 用自定义 prompt 建立特定主题的追踪流

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Edition is a fast, self-hosted, single-user RSS and Atom feed reader built to make heavy subscription lists calm and
> L56: - **AI pipeline:** Uses LunaRoute (`https://gw.lunaroute.com/v1`) for embeddings (`/v1/embeddings`), fast calibrate
> L62: An agent can follow `llms.txt` on your behalf. Feed reading and Read It Later work without a LunaRoute key. Add one

## 星数曲线

```mermaid
xychart-beta
    title "obra/edition 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 76
    line [4, 6, 11, 13, 36, 48, 54, 63, 65, 66, 68, 69, 70, 70]
```

2026-11-29 4 → 2026-12-17 70（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `195008b34eac` · [字段定义](../../DATASET.md)*
