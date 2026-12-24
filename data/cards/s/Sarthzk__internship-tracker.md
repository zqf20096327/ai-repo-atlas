# Sarthzk/internship-tracker

⭐ 234 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**印度科技实习岗位自动追踪清单，附 Telegram 通知**

定时抓取 190+ 家公司官方招聘页，筛选印度地区技术类实习岗位并与上次结果对比，新增条目写入 data/listings.json 并重新生成 README 列表；按 Software Engineering、Data & ML、Hardware 等类别组织，含发布天数与截止字段。通过 GitHub Actions 定时任务运行，无服务器无数据库，仓库本身即数据存储；官方 Telegram 频道推送提醒，90 天内关闭岗位归档至 README-archive.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 定时抓取 190+ 家公司官方招聘页并增量对比
- 按职能分 7 类组织岗位列表，标注发布天数与批次/时长
- Telegram 频道推送新岗位提醒，链接指向公司官方页面
- 无服务器架构：仓库即数据库，附 STATUS.md 监控各公司页面健康状态

## 适用场景

- 查找印度或 remote-India 的技术类实习岗位
- 通过 Telegram 及时获知大厂和初创的新实习发布
- 按方向（软件开发、数据/ML、硬件等）浏览在招实习

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L1: # India Tech Internships Tracker
> L3: An automatically updated list of **tech internships in India** (and remote-India) from the career
> L10: A GitHub Actions job checks each company's official career page on a schedule, keeps only

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 153 --> 241
    line [160, 166, 169, 174, 177, 178, 180, 185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222, 228, 230, 232, 233, 234]
```

2026-11-25 160 → 2026-12-24 234（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `86ffe4e790e8` · [字段定义](../../DATASET.md)*
