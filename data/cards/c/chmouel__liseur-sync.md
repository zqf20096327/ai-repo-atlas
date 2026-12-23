# chmouel/liseur-sync

⭐ 36 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/chmouel/liseur-sync) · [官网](https://chmouel.github.io/liseur-sync/) · 个人维护

**自托管的阅读进度同步与统计服务器，支持多设备多阅读器**

用 Go 编写的自托管服务器，将书籍、阅读进度与阅读统计在多设备间保持一致。功能覆盖 EPUB 图书库索引（可直接读取普通文件夹或 Calibre 库而不移动文件）、OPDS 1.2/2.0 浏览下载、跨设备进度同步（含段落级位置，旧更新不覆盖新进度）、标注/笔记/书签同步、有声书播放与转录、生词复习同步及阅读时长统计。单二进制运行，默认 SQLite，可选 PostgreSQL；支持多用户与 REST API，另有可选的 MCP 连接供 AI 助手查询书籍与进度。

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

- 跨设备同步阅读进度、高亮、笔记与书签，段落级精确定位
- 索引普通文件夹或 Calibre 库的 EPUB，不移动原文件
- 播放伴随 EPUB 的有声书，页面跟随朗读并支持句子高亮
- 可选 MCP 连接让 ChatGPT 等助手查询书籍、进度与生词

## 适用场景

- 在 KOReader、Android 阅读器和网页阅读器之间同步阅读进度
- 自建带 OPDS 目录的家庭电子书与有声书服务器
- 追踪阅读时长、连续天数和阅读速度等统计数据

## 场景标签

 · 领域:阅读工具/自托管服务

## 证据(README 行号)

> L5:  A self-hosted library and reading-sync server for Liseur, KOReader, CrossPoint, and the web.
> L51: - An optional MCP connection for ChatGPT and other assistants to ask about books, characters, reading progress, hig

## 星数曲线

```mermaid
xychart-beta
    title "chmouel/liseur-sync 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 24 --> 37
    line [25, 26, 28, 29, 30, 31, 32, 33, 35, 36, 36]
```

2026-11-24 25 → 2026-12-23 36（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6d6fae7a781c` · [字段定义](../../DATASET.md)*
