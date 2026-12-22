# Sarthzk/internship-tracker

⭐ 232 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**印度科技公司实习岗位自动汇总清单，附 Telegram 提醒**

通过 GitHub Actions 定时抓取 190+ 家公司官方招聘页，筛选位于印度的技术类实习岗位，与上次结果对比后将新岗位写入 data/listings.json 并重新生成 README 页面。无服务器、无数据库，仓库本身即数据存储；按软件工程、数据与 ML、量化、硬件等类别组织条目，含岗位年龄、期限、申请链接。提供官方 Telegram 频道推送更新，并维护 90 天已关闭岗位归档与抓取健康状态文件。声明为非官方社区项目，链接指向公司官方招聘页。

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

- GitHub Actions 定时抓取 190+ 家公司官方招聘页并去重更新
- 无服务器无数据库，仓库即数据源（data/listings.json + 自动生成页面）
- 按 Software Engineering、Data & ML、Quant、Hardware 等类别组织 66 个开放岗位
- 官方 Telegram 频道 t.me/tech_internships 推送提醒，附 90 天归档与 STATUS.md 健康状态

## 适用场景

- 在印学生查找大型科技公司、银行、初创的实习岗位
- 订阅 Telegram 获取新实习岗位提醒
- 查看某家公司招聘页是否可被持续追踪（STATUS.md）

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L1: # India Tech Internships Tracker
> L10: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L12: New postings are saved to `data/listings.json` and this page is regenerated.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `980af73c70d1` · [字段定义](../../DATASET.md)*
