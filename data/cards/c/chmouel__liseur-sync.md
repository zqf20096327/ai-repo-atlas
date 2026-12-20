# chmouel/liseur-sync

⭐ 35 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/chmouel/liseur-sync) · [官网](https://chmouel.github.io/liseur-sync/) · 个人维护

**自托管书库与阅读进度/统计同步服务器，供多端阅读器使用**

以单个 Go 二进制运行的自托管服务器，默认 SQLite 亦可接 PostgreSQL，支持多用户。功能分三块：书库管理（索引本地或 Calibre 目录中的 EPUB、OPDS 1.2/2.0 目录、上传/删除、CSV 导出）；阅读同步（跨设备同步进度、高亮、笔记、书签，浏览器 EPUB 阅读与有声书播放，与 Audiobookshelf/Spotify 有声书进度互通，词汇复习与阅读统计）；连接层（Android 阅读器 Liseur、KOReader、CrossPoint、REST API，以及供 ChatGPT 等助手查询书籍信息的可选 MCP 连接）。部署依赖 Docker。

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

- 跨设备同步阅读进度、高亮、笔记、书签与阅读统计
- OPDS 1.2/2.0 目录与 Calibre 书库索引，不移动原文件
- 有声书播放与转录，可与 Audiobookshelf/Spotify 同步进度
- 可选 MCP 连接供 ChatGPT 等助手查询书籍与阅读进度

## 适用场景

- 在手机、电纸书与网页阅读器之间同步阅读进度和笔记
- 自建书库并通过 OPDS 在多个阅读应用中浏览下载
- 把电子书和有声书的听读进度统一跟踪与统计

## 场景标签

 · 领域:阅读/电子书工具

## 证据(README 行号)

> L5:  A self-hosted library and reading-sync server for Liseur, KOReader, CrossPoint, and the web.
> L50: - An optional MCP connection for ChatGPT and other assistants to ask about books, characters, reading progress, hig

## 星数曲线

```mermaid
xychart-beta
    title "chmouel/liseur-sync 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-20"]
    y-axis "stars" 22 --> 36
    line [23, 25, 26, 28, 29, 30, 31, 32, 33, 35, 35]
```

2026-11-21 23 → 2026-12-20 35（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bc5ab4df9b78` · [字段定义](../../DATASET.md)*
