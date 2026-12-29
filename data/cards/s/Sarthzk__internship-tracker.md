# Sarthzk/internship-tracker

⭐ 240 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**印度技术实习岗位自动追踪清单：学生找实习信息**

通过 GitHub Actions 定时抓取 190+ 家公司官方招聘页面，筛选位于印度的技术类实习岗位，与上次结果对比后更新到 data/listings.json 并重新生成 README 页面。无服务器、无数据库，仓库本身即数据存储。按软件工程、数据与机器学习、量化交易、硬件等类别组织，附职位发布天数与公司类型标签，并通过 Telegram 频道 t.me/tech_internships 推送新岗位提醒，链接一律指向公司官方页面。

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

- GitHub Actions 定时抓取 190+ 家公司官方招聘页并做增量对比
- 无服务器无数据库，仓库自身作为数据存储
- 按 Software Engineering / Data & ML / Quant 等类别组织岗位
- Telegram 频道推送提醒，附 90 天归档与监控健康状态页

## 适用场景

- 查找印度或远程印度的科技公司实习岗位
- 订阅 Telegram 频道获取新发布的实习提醒
- 核对目标公司在官方招聘页的实习 openings

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: An automatically updated list of **tech internships in India** (and remote-India) from the career
> L12: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L14: New postings are saved to `data/listings.json` and this page is regenerated.

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 24 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 172 --> 246
    line [178, 180, 185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222, 228, 230, 232, 233, 234, 236, 237, 238, 240, 240]
```

2026-11-30 178 → 2026-12-29 240（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3e3dcdc6c898` · [字段定义](../../DATASET.md)*
