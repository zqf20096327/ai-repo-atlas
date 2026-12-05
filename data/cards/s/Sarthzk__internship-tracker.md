# Sarthzk/internship-tracker

⭐ 190 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**面向印度学生的科技实习信息自动追踪清单**

通过 GitHub Actions 定时任务抓取 160+ 家公司官方招聘页面，筛选印度地区的技术类实习，与上次抓取结果比对后将新增职位写入 listings.json 并重新生成本页；无服务器无数据库，仓库本身即数据存储。职位按类别分组并标注公司类型，关闭的职位归档至 README-archive.md，监控状态记录于 STATUS.md。提供 Telegram 频道推送提醒，链接一律指向公司官方页面，声明为非官方社区项目。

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

- GitHub Actions 定时抓取 160+ 家公司官方招聘页并做增量比对
- 无服务器架构：仓库本身即数据库，数据存于 listings.json
- Telegram 频道推送新职位提醒
- 关闭职位 90 天归档与各公司监控健康状态页（STATUS.md）

## 适用场景

- 查找印度地区科技公司（含 remote-India）的实习岗位
- 通过 Telegram 订阅获取新实习职位提醒
- 了解印度大型科技公司、银行、创业公司的招聘动向

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: An automatically updated list of **tech internships in India** (and remote-India) from the career
> L10: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L13: There is no server and no database: this repository is the database.

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 115 --> 196
    line [121, 133, 137, 141, 145, 148, 149, 151, 153, 154, 155, 158, 159, 160, 166, 169, 174, 177, 178, 180, 185, 187, 190]
```

2026-11-08 121 → 2026-12-05 190（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a6cca2fe8553` · [字段定义](../../DATASET.md)*
