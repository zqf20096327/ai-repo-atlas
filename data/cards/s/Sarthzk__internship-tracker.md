# Sarthzk/internship-tracker

⭐ 240 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**为印度学生自动追踪 190+ 公司技术实习岗位并推送 Telegram 通知**

通过 GitHub Actions 定时抓取 190+ 家公司官方招聘页，筛选位于印度的技术实习岗位，与上次抓取结果比对后写入 data/listings.json 并重新生成 README 榜单。无服务器、无数据库，仓库本身即数据存储。岗位按软件工程、数据与 ML、量化、硬件等类别分组，展示公司类型标签、地点、期限与发布天数；90 天内关闭的岗位归档至 archive 文件，各公司页面抓取健康度记录在 STATUS.md。官方通知渠道为 Telegram。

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

- GitHub Actions 定时抓取并去重更新，无服务器无数据库
- 覆盖 Google、Microsoft、Amazon、Nvidia、Goldman Sachs 等 190+ 家公司职业页
- 按 Software Engineering / Data & ML / Quant / Hardware 等类别分组展示
- 关闭岗位 90 天归档，抓取健康度在 STATUS.md 公示

## 适用场景

- 查找印度或 remote-India 的技术实习岗位
- 通过 Telegram 频道接收新岗位上线提醒
- 查看目标公司职业页是否有新实习职位发布

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L1: # India Tech Internships Tracker
> L10: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L13: There is no server and no database: this repository is the database.

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 168 --> 244
    line [174, 177, 178, 180, 185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222, 228, 230, 232, 233, 234, 236, 237, 238]
```

2026-11-28 174 → 2026-12-27 238（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5484ea3a9626` · [字段定义](../../DATASET.md)*
