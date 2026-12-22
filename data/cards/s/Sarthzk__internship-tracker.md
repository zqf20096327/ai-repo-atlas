# Sarthzk/internship-tracker

⭐ 232 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**面向印度学生自动追踪 190+ 公司官网技术实习岗位的清单**

该仓库维护一份印度地区技术实习岗位清单，由 GitHub Actions 定时抓取 190 余家公司的官方招聘页面，筛选位于印度的技术岗位并与上次结果比对，新岗位写入 data/listings.json 并重新生成页面；当前含 67 条开放实习，按软件工程、数据与 ML、量化、硬件等类别分组。无服务器、无数据库，仓库本身即数据库；通过 Telegram 频道 t.me/tech_internships 推送提醒，90 天内关闭岗位归档于 README-archive.md，各公司监控健康状态记录于 STATUS.md。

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

- GitHub Actions 定时抓取 190+ 公司官网招聘页并增量比对
- 新岗位写入 data/listings.json 并自动重新生成页面
- Telegram 频道 t.me/tech_internships 推送岗位提醒
- 90 天内关闭岗位归档，监控健康状态记录于 STATUS.md

## 适用场景

- 查找印度各大厂与初创公司的技术实习岗位
- 通过 Telegram 获取新实习岗位上线提醒
- 按软件工程、数据 ML、量化、硬件等类别浏览岗位

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: An automatically updated list of **tech internships in India** (and remote-India) from the career
> L10: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L13: There is no server and no database: this repository is the database.

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 24 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 152 --> 239
    line [159, 160, 166, 169, 174, 177, 178, 180, 185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222, 228, 230, 232, 232]
```

2026-11-23 159 → 2026-12-22 232（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7c5937eaa639` · [字段定义](../../DATASET.md)*
