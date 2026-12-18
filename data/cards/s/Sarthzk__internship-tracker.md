# Sarthzk/internship-tracker

⭐ 228 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**面向印度学生的科技公司实习信息自动追踪清单，附 Telegram 提醒**

该仓库通过 GitHub Actions 定时任务抓取 190+ 公司官方招聘页，筛选位于印度的技术类实习岗位，与上次结果比对后将新岗位写入 listings.json 并重新生成 README 列表。无服务器、无数据库，仓库本身即数据存储；90 天内关闭的岗位归档至 archive 文件，各公司页面的监控健康状况记录在 STATUS.md。官方 Telegram 频道 t.me/tech_internships 推送提醒，链接均指向公司官方招聘页，声明为非官方社区项目、列表不保证完整。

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

- 定时抓取 190+ 公司官方招聘页并自动更新岗位列表
- GitHub Actions 无服务器运行，仓库本身即数据库
- Telegram 频道推送新岗位提醒
- 按 Software Engineering/Data & ML/Product 等类别组织条目

## 适用场景

- 查找印度大厂与初创公司的技术实习岗位
- 通过 Telegram 及时获取新发布的实习信息
- 在申请前核对岗位是否仍然有效

## 场景标签

`网页抓取` `精选清单` · 领域:效率与自动化

## 证据(README 行号)

> L1: # India Tech Internships Tracker
> L10: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L12: New postings are saved to `data/listings.json` and this page is regenerated.

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 147 --> 235
    line [154, 155, 158, 159, 160, 166, 169, 174, 177, 178, 180, 185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222, 228]
```

2026-11-19 154 → 2026-12-18 228（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f87305369865` · [字段定义](../../DATASET.md)*
