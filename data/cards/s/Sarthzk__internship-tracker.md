# Sarthzk/internship-tracker

⭐ 193 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**为印度学生自动追踪 160+ 公司技术实习岗位并发 Telegram 通知**

通过 GitHub Actions 定时任务抓取 160 余家印度公司（大型科技、银行、初创等）的官方招聘页面，筛选位于印度的技术类实习岗位，与上次结果比对后更新 listings.json 并重新生成本页面；架构无服务器、无数据库，仓库本身即数据库。岗位按软件工程、数据与 ML、硬件等类别组织并标注公司类型与岗位年龄，已关闭岗位归档至 archive 文件，监控状态记录在 STATUS.md，新岗位通过 Telegram 频道推送。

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

- GitHub Actions 定时抓取并自动更新，无服务器、无数据库，仓库即数据
- 覆盖 160+ 家公司官方招聘页，链接直达公司官网
- 按类别组织岗位并保留 90 天关闭岗位归档与监控状态页
- Telegram 频道推送新岗位通知

## 适用场景

- 查找印度地区科技公司、银行、初创的实习岗位
- 通过 Telegram 及时获知新发布的实习信息
- 按类别浏览软件工程、数据与 ML 等方向的实习列表

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L1: # India Tech Internships Tracker
> L10: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L12: New postings are saved to `data/listings.json` and this page is regenerated.

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 114 --> 199
    line [121, 133, 137, 141, 145, 148, 149, 151, 153, 154, 155, 158, 159, 160, 166, 169, 174, 177, 178, 180, 185, 187, 190, 192, 192]
```

2026-11-08 121 → 2026-12-08 192（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `c9ba1e286d18` · [字段定义](../../DATASET.md)*
