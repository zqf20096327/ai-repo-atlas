# Sarthzk/internship-tracker

⭐ 228 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**印度技术实习自动追踪清单，附 Telegram 提醒**

通过 GitHub Actions 定时任务抓取 190+ 家公司官方招聘页，筛选位于印度（含 remote-India）的技术类实习，与上次结果比对后写入 data/listings.json 并重新生成本页面。按 Software Engineering、Data & ML、Quant 等类别排序展示职位，标注公司类型、发布天数与申请链接；90 天内关闭的职位归档至 README-archive.md，各公司监控状态记录在 STATUS.md。无服务器无数据库，仓库本身即数据源，官方 Telegram 频道 t.me/tech_internships 推送提醒。README 声明这是非官方社区项目，列表不保证完整，需在公司官网核实。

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

- GitHub Actions 定时抓取 190+ 家公司官方招聘页，自动更新
- 按 Software Engineering / Data & ML / Quant & Trading 等类别组织，标注公司类型与职位年龄
- 无服务器无数据库架构，仓库本身即数据源
- Telegram 频道提醒与 STATUS.md 监控健康状态

## 适用场景

- 我在印度找软件工程或数据方向实习，想看最新职位汇总
- 我想通过 Telegram 及时收到新实习岗位提醒
- 我想确认某家公司招聘页是否还在正常被追踪

## 场景标签

`网页抓取` `精选清单` · 领域:效率与自动化

## 证据(README 行号)

> L3: An automatically updated list of **tech internships in India** (and remote-India) from the career
> L10: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L12: New postings are saved to `data/listings.json` and this page is regenerated.

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 147 --> 228
    line [153, 154, 155, 158, 159, 160, 166, 169, 174, 177, 178, 180, 185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222]
```

2026-11-18 153 → 2026-12-17 222（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1671b5c681da` · [字段定义](../../DATASET.md)*
