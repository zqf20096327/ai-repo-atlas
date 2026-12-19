# Sarthzk/internship-tracker

⭐ 232 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**印度科技实习自动追踪清单：160+公司官网抓取+Telegram 通知**

以 GitHub Actions 定时抓取 190+ 公司（大厂、银行、初创）官方招聘页，筛选印度地区技术类实习并与上次结果比对，新职位写入 data/listings.json 并自动重新生成 README；无服务器、无数据库，仓库本身即数据存储。提供 Telegram 频道推送，另维护 90 天内关闭职位的归档与各公司监控健康状态页。声明为非官方社区项目，链接均指向公司官网。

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

- GitHub Actions 定时抓取 190+ 公司官网，自动比对新增职位
- 无服务器无数据库架构，仓库即数据源
- Telegram 官方频道推送新职位
- 按软件工程、Data & ML、量化、硬件等类别组织清单

## 适用场景

- 作为印度学生追踪大厂与初创的实习开放情况
- 通过 Telegram 及时获取新发布的实习职位
- 查看 90 天内关闭职位的归档了解招聘节奏

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L10: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L12: New postings are saved to `data/listings.json` and this page is regenerated.
> L13: There is no server and no database: this repository is the database.

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 148 --> 237
    line [155, 158, 159, 160, 166, 169, 174, 177, 178, 180, 185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222, 228, 230]
```

2026-11-20 155 → 2026-12-19 230（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f5e05543c0d6` · [字段定义](../../DATASET.md)*
