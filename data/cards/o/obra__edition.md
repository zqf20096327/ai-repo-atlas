# obra/edition

⭐ 72 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/obra/edition) · 个人维护

**自托管单用户 RSS/Atom 阅读器，含 AI 故事聚类与中립摘要**

单静态 Go 二进制内嵌 React/TS Web 应用，以纯 Go SQLite（WAL 模式、FTS5 全文检索、进程内向量索引）为存储，数据落在单个 edition.db 文件中。核心机制：文章经可读性提取、嵌入、事件聚类、中性摘要生成、主题分类与时间版面合成流水线处理，同事件多源报道折叠为一张带内联引用的故事卡；通过加/减标记调整排序且保留时间序历史；内置 Read It Later、离线 PWA 同步、OPML 2.0 导入导出与 FreshRSS 历史迁移。AI 模型经 LunaRoute 网关调用并可通过环境变量配置，未设 key 时 AI 功能暂停，而订阅阅读与 Read It Later 仍可使用。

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

- 多源同事件报道聚类为单张带内联引用的中性故事卡
- 可编辑 prompt 驱动的自动/自定义主题流，保存前支持实时预览匹配
- 嵌入、判定模型、LLM 均可经环境变量在运行时切换
- 离线优先 PWA 与 FTS5/进程内向量索引，无外部数据库服务器

## 适用场景

- 自托管管理大量订阅源并按日查看主题版面
- 将多源重复报道合并为一条带出处的摘要阅读
- 从 FreshRSS 迁移历史数据并重建聚类
- 保存文章稍后阅读并全文离线浏览

## 场景标签

`文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Edition is a fast, self-hosted, single-user RSS and Atom feed reader built to make heavy subscription lists calm and
> L56: - **AI pipeline:** Uses LunaRoute (`https://gw.lunaroute.com/v1`) for embeddings (`/v1/embeddings`), fast calibrate
> L62: An agent can follow `llms.txt` on your behalf. Feed reading and Read It Later work without a LunaRoute key. Add one

## 星数曲线

```mermaid
xychart-beta
    title "obra/edition 星数(近 15 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 78
    line [4, 6, 11, 13, 36, 48, 54, 63, 65, 66, 68, 69, 70, 72, 72]
```

2026-11-29 4 → 2026-12-19 72（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `91639c8002cf` · [字段定义](../../DATASET.md)*
