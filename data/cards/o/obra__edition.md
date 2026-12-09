# obra/edition

⭐ 54 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/obra/edition) · 个人维护

**自托管 RSS/Atom 阅读器：聚合同一事件为中性简报**

面向重度订阅用户的单用户自托管 RSS/Atom 阅读器，将多个来源对同一事件的报道聚类为带引用的中性故事简报，按早/午/晚生成日期化 Front Page，支持自定义提示词驱动的主题流、More/Less 亲和排序、内置稍后读、Readability 全文提取与离线 PWA 同步。技术上是单个静态 Go 二进制加内嵌 React 前端，数据存于单文件 SQLite（WAL + FTS5 + 进程内向量索引）。AI 功能需配置 LunaRoute 网关 API key，未设置时 AI 任务暂停、订阅阅读仍可用。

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

- 多来源报道聚合成带引用的中性故事简报，支持语义检索 Previous Coverage
- 自定义主题流：用名称加聚类提示词创建，保存前可预览匹配帖子
- 单个静态 Go 二进制 + 单文件 SQLite，无外部数据库服务器
- 支持 OPML 导入导出与 FreshRSS SQLite 历史完整迁移

## 适用场景

- 聚合大量订阅源，把重复报道压成一条简报来读
- 按自定义主题（如某公司/产品）追踪跨源报道
- 在手机离线阅读订阅内容
- 从 FreshRSS 迁移现有订阅与已读状态

## 场景标签

`语义搜索` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: Edition is a fast, self-hosted, single-user RSS and Atom feed reader built to make heavy subscription lists calm and
> L55: - **AI pipeline:** Uses LunaRoute (`https://gw.lunaroute.com/v1`) for embeddings (`/v1/embeddings`), fast calibrate
> L61: An agent can follow `llms.txt` on your behalf. Feed reading and Read It Later work without a LunaRoute key. Add one

## 星数曲线

```mermaid
xychart-beta
    title "obra/edition 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 0 --> 59
    line [4, 6, 11, 13, 36, 48, 54]
```

2026-11-29 4 → 2026-12-09 54（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0d7f477185ff` · [字段定义](../../DATASET.md)*
