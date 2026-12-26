# Sarthzk/internship-tracker

⭐ 237 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**印度科技实习自动追踪清单：160+公司官网抓取并推送 Telegram 提醒**

通过 GitHub Actions 定时抓取 190+ 家公司（Google、Microsoft、Amazon、高盛等）官方招聘页，筛选位于印度的技术实习岗位并与上次快照对比，新职位写入 data/listings.json 并自动重新生成本 README 页面。无服务器、无数据库，仓库本身即数据存储。官方提醒渠道为 Telegram；链接始终指向公司官方招聘页。已关闭职位归档 90 天，各公司监控状态记录在 STATUS.md。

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

- GitHub Actions 定时抓取 190+ 家公司官方招聘页并自动更新
- 仅保留印度地区技术实习岗位，与上次快照对比检测新职位
- 无服务器无数据库，仓库即数据（data/listings.json）
- Telegram 频道推送提醒，附公司类型标签与岗位年龄字段

## 适用场景

- 我想找印度地区的软件工程、数据科学类实习岗位
- 我想及时收到大厂实习职位开放的 Telegram 提醒
- 我想按硬件、量化、产品等分类浏览可申请的实习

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
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 163 --> 243
    line [169, 174, 177, 178, 180, 185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222, 228, 230, 232, 233, 234, 236, 237]
```

2026-11-27 169 → 2026-12-26 237（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a88ee1b0b812` · [字段定义](../../DATASET.md)*
