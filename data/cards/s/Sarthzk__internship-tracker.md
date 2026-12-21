# Sarthzk/internship-tracker

⭐ 232 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**印度科技实习岗位自动追踪清单，配 Telegram 提醒**

通过 GitHub Actions 定时抓取 190+ 家公司的官方招聘页面，筛选印度地区科技类实习岗位并与上次快照对比，新岗位写入 data/listings.json 并重新生成 README 列表；按软件工程、Data & ML、量化、硬件等类别组织，含公司类型标签与岗位发布天数。无服务器无数据库，仓库本身即数据存储，Telegram 频道 t.me/tech_internships 提供提醒，90 天内关闭岗位归档于 README-archive.md。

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

- GitHub Actions 定时抓取 190+ 家公司官方招聘页并做差异对比
- 按 Software Engineering / Data & ML / Quant / Hardware 等类别组织岗位
- 无服务器架构：仓库本身即数据库，STATUS.md 记录监控健康度
- Telegram 频道推送新岗位提醒，链接直达官方招聘页

## 适用场景

- 查找印度地区大小厂与初创公司的科技实习岗位
- 通过 Telegram 及时获知新发布的实习机会
- 求职前按公司官方链接核验岗位真实性

## 场景标签

`网页抓取` `精选清单` · 领域:效率与自动化

## 证据(README 行号)

> L3: An automatically updated list of **tech internships in India** (and remote-India) from the career
> L10: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L13: There is no server and no database: this repository is the database.

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 152 --> 239
    line [159, 160, 166, 169, 174, 177, 178, 180, 185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222, 228, 230, 232, 232]
```

2026-11-22 159 → 2026-12-21 232（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f432afddeb2b` · [字段定义](../../DATASET.md)*
