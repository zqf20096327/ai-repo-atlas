# Sarthzk/internship-tracker

⭐ 248 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**为印度学生自动追踪 190+ 公司官网的技术实习信息**

通过 GitHub Actions 定时抓取 190+ 家公司（大型科技、银行、初创）官方招聘页，筛出印度地区的技术类实习，与上次结果对比后将新增条目存入 data/listings.json 并重新生成页面。无服务器无数据库，仓库本身即数据。新帖子推送到 Telegram 频道，条目按软件工程、数据与 ML、量化、硬件等类别组织，90 天前关闭的归档至 README-archive.md，并维护被监控公司健康状态的 STATUS.md。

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

- GitHub Actions 定时抓取 190+ 家公司官方招聘页并对比新旧职位
- 无服务器无数据库，仓库即数据源
- Telegram 频道推送新实习信息
- 按类别分组并列出条目年龄，超 90 天条目标注警告且不推送

## 适用场景

- 我在找印度或远程印度的技术实习机会
- 我想订阅 Telegram 及时收到新职位提醒
- 我想直接从公司官方招聘页提交申请

## 场景标签

`网页抓取` `工作流自动化` `精选清单` · 领域:效率与自动化

## 证据(README 行号)

> L5: An automatically updated list of **tech internships in India** (and remote-India) from the career
> L12: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L15: The tracker has no server and no database: this repository is the database.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a16fc3e3acf9` · [字段定义](../../DATASET.md)*
