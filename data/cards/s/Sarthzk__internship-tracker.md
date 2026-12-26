# Sarthzk/internship-tracker

⭐ 237 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**印度科技实习自动追踪清单：爬取 190+ 公司官网并推送 Telegram 提醒**

通过 GitHub Actions 定时抓取 190+ 家公司官方招聘页，筛选位于印度的科技类实习岗位，与上次抓取结果比对后将新增岗位写入 data/listings.json 并重新生成 README 清单；按软件工程、数据与 ML、量化、硬件、产品等类别组织，附岗位时长、批次、发布天数等字段。无服务器、无数据库，仓库本身即数据库；官方通知渠道为 Telegram，已关闭岗位归档至 archive 文件，各公司抓取健康状态记录在 STATUS.md。面向想在印度科技公司实习的学生。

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

- GitHub Actions 定时抓取并自动更新，无服务器、无数据库
- 从 190+ 家公司官方招聘页筛选印度地区科技实习
- Telegram 频道推送新岗位，链接直达公司官方页面
- 按类别组织清单，另提供 90 天归档与抓取健康状态页

## 适用场景

- 查找印度各大科技公司最新的实习岗位
- 订阅 Telegram 频道获取新实习提醒
- 求职前核对某公司当前开放的实习职位

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: An automatically updated list of **tech internships in India** (and remote-India) from the career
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bcc060eea96a` · [字段定义](../../DATASET.md)*
