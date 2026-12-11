# DataTalksClub/datatalksclub.github.io

⭐ 428 · Python · 推送 2026-12-09 · [GitHub](https://github.com/DataTalksClub/datatalksclub.github.io) · [官网](https://datatalks.club) · 组织维护

**数据从业者的全球在线社区 DataTalks.Club 的静态网站源码**

该仓库是 datatalks.club 社区网站的源码与内容，为数据科学、机器学习、AI 与数据工程从业者提供文章、播客、图书、活动、人物目录与开源工具展示等页面。站点为内容优先的静态架构：markdown 页面加 YAML 数据文件与可复用模板，主要实体以集合组织，本地用 make install 安装 Rustkyll 二进制、make serve 启动开发服务器，另提供 Python/npm 辅助脚本从模板创建人物、图书、活动等内容。注意 README 声明新内容已迁移至新站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 静态站点：markdown 内容 + YAML 数据 + Liquid 模板，集合化组织播客/图书/人物/课程等实体
- make install 安装 Rustkyll 二进制，make serve 启动本地开发服务器
- uv 辅助脚本支持从模板创建内容、从 DOCX 生成文章草稿
- 导航、活动、公告、赞助商由 _data YAML 文件驱动

## 适用场景

- 向社区网站投稿文章、播客或活动信息
- 在本地运行和修改 datatalks.club 站点
- 维护社区的人物目录与课程页面

## 场景标签

 · 领域:社区/内容网站

## 证据(README 行号)

> L9: This repository contains the source code and content for datatalks.club, a Rustkyll-built community website for data
> L13: - Static website built with Rustkyll
> L15: - Main entities are modeled as collections (`_posts`, `_podcast`, `_books`, `_people`, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "DataTalksClub/datatalksclub.github.io 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 409 --> 429
    line [410, 411, 412, 413, 414, 415, 416, 418, 420, 421, 422, 425, 426, 427, 428, 428]
```

2026-11-12 410 → 2026-12-11 428（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `94e1c947230c` · [字段定义](../../DATASET.md)*
