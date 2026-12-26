# obra/edition

⭐ 74 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/obra/edition) · 个人维护

**自托管 RSS 阅读器：同事件聚合为中性简报**

单用户自托管 RSS/Atom 阅读器，面向重度订阅列表的读者。核心机制：重叠报道经嵌入与事件聚类折叠为一张带内联来源引用的故事简报卡，定时生成早/午/晚版 Front Page；支持自定义 prompt 驱动的主题流、语义搜索历史报道的 Previous Coverage、Read It Later、全文提取、离线 PWA 同步、OPML/FreshRSS 迁移与 Passkeys/OIDC 登录。单 Go 二进制 + 内嵌 React 前端 + SQLite（WAL/FTS5/进程内向量索引），无外部数据库。AI 功能需配置 API key，未设 key 时 AI 任务暂停，订阅阅读与 Read It Later 仍可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多源报道聚类为带内联引用的中性故事简报
- 纯 Go SQLite（WAL+FTS5）与进程内 int8 量化向量索引，单文件数据库
- AI 模型与网关全部经环境变量运行时可配置，无 key 时 AI 暂停
- 离线优先 PWA 同步与 Google Reader 式键盘导航

## 适用场景

- 订阅源过多时把重复报道收敛为每日简报
- 用自定义 prompt 建立个人主题流并预览匹配
- 跨设备离线阅读并保留完整时间线历史
- 从 FreshRSS 或 OPML 迁移既有订阅

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Edition is a fast, self-hosted, single-user RSS and Atom feed reader built to make heavy subscription lists calm and
> L56: - **AI pipeline:** Uses LunaRoute (`https://gw.lunaroute.com/v1`) for embeddings (`/v1/embeddings`), fast calibrate

## 星数曲线

```mermaid
xychart-beta
    title "obra/edition 星数(近 16 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 0 --> 81
    line [4, 6, 11, 13, 36, 48, 54, 63, 65, 66, 68, 69, 70, 72, 74, 74]
```

2026-11-29 4 → 2026-12-26 74（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ffda77f2a343` · [字段定义](../../DATASET.md)*
