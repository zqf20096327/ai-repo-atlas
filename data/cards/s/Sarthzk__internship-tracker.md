# Sarthzk/internship-tracker

⭐ 233 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**自动聚合印度科技公司实习岗位并推送 Telegram 提醒的清单**

由 GitHub Actions 定时任务抓取 190+ 公司官方招聘页，筛选印度地区技术类实习并与上次结果比对，新增岗位写入 data/listings.json 并重新生成 README 清单；无服务器无数据库，仓库本身即数据存储。岗位按软件工程、Data & ML、量化、硬件、产品等类别分组，附公司类型标签与岗位年龄；另有 Telegram 频道提醒与 STATUS.md 健康页，90 天内关闭岗位归档至 README-archive.md。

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

- GitHub Actions 定时抓取 190+ 公司官方招聘页并增量比对
- 无服务器/无数据库架构，仓库即数据源（data/listings.json）
- 岗位按 7 个类别分组，附公司类型标签与发布天数
- Telegram 频道提醒与每公司抓取健康状态页

## 适用场景

- 想在印度科技公司找技术实习的学生定期查看新岗位
- 通过 Telegram 频道接收实习岗位上新提醒
- 求职前核对岗位是否仍开放并直达官方招聘页申请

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
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 152 --> 240
    line [159, 160, 166, 169, 174, 177, 178, 180, 185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222, 228, 230, 232, 233]
```

2026-11-24 159 → 2026-12-23 233（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8227d020d87d` · [字段定义](../../DATASET.md)*
