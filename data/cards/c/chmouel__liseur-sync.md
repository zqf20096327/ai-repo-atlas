# chmouel/liseur-sync

⭐ 35 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/chmouel/liseur-sync) · [官网](https://chmouel.github.io/liseur-sync/) · 个人维护

**自托管的阅读进度同步与统计服务器，服务 Liseur/KOReader 等阅读器**

用 Go 编写的单二进制自托管服务器，聚合书籍库、阅读进度同步与阅读统计：索引本地或 Calibre 目录中的 EPUB，不经 OPDS 1.2/2.0 浏览下载，支持多用户与文件夹级权限；进度同步含段落级定位且旧更新不覆盖新进度，另同步高亮、笔记、书签与生词复习。默认 SQLite，可切换 PostgreSQL；提供浏览器阅读器、有声书播放与转录、REST API 及可选 MCP 连接供 AI 助手查询书籍与进度。安装依赖 Docker，也可从源码构建。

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

- 跨设备同步阅读位置（含段落级精确定位）与高亮、笔记、书签
- 索引本地或 Calibre 目录，OPDS 1.2/2.0 浏览下载，CSV 导出
- 有声书播放与转录生成，与 Audiobookshelf 同步听读位置
- 可选 MCP 连接供 ChatGPT 等助手查询书籍与阅读进度

## 适用场景

- 在手机阅读器、墨水屏和网页端之间同步阅读进度与笔记
- 自建电子书与有声书服务器并追踪阅读统计
- 让 AI 助手查询书籍角色、进度与高亮内容

## 场景标签

 · 领域:阅读/自托管服务

## 证据(README 行号)

> L18: LiseurSync keeps books, reading positions, and reading statistics together across devices. It runs as a single Go b
> L51: - An optional MCP connection for ChatGPT and other assistants to ask about books, characters, reading progress, hig

## 星数曲线

```mermaid
xychart-beta
    title "chmouel/liseur-sync 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 24 --> 36
    line [25, 26, 28, 29, 30, 31, 32, 33, 35, 35]
```

2026-11-22 25 → 2026-12-21 35（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `69743cb410af` · [字段定义](../../DATASET.md)*
