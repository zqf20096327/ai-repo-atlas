# Sarthzk/internship-tracker

⭐ 248 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**为印度学生自动汇总科技公司实习信息并推送 Telegram 提醒**

通过 GitHub Actions 定时抓取 190+ 家公司官方招聘页，筛选印度地区技术类实习，与上次结果对比后将新职位写入 data/listings.json 并重新生成本页面。无服务器、无数据库，仓库本身即数据存储；岗位按软件工程、数据与 ML、量化、硬件等类别列出并标注发布天数，超过 90 天的条目标记警告且不推送。Telegram 提醒经由官方频道 t.me/tech_internships 发送，链接均指向公司官方招聘页。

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

- GitHub Actions 定时抓取 190+ 家公司招聘页并做增量对比
- 无服务器无数据库架构，仓库即数据源
- 岗位按类别组织并标注发布天数与警告标记
- Telegram 官方频道推送新岗位提醒

## 适用场景

- 我想找印度地区的大厂技术实习并第一时间获知新岗位
- 我要筛选软件工程、ML、量化等方向的实习列表
- 我想确认某家公司目前是否有开放实习职位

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
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 179 --> 254
    line [185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222, 228, 230, 232, 233, 234, 236, 237, 238, 240, 247, 248, 248]
```

2026-12-03 185 → 2027-01-01 248（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `7c5b7abd573b` · [字段定义](../../DATASET.md)*
