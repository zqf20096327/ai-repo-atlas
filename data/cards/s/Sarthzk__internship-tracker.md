# Sarthzk/internship-tracker

⭐ 190 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**自动追踪印度科技公司实习岗位并向 Telegram 推送提醒**

通过 GitHub Actions 定时抓取 160+ 家公司官方招聘页面，筛选位于印度的技术类实习岗位，与上次抓取结果对比后保存到 data/listings.json 并重新生成本页面。仓库本身即数据库，无服务器与数据库部署。新岗位通过 Telegram 频道推送提醒；链接始终指向公司官方招聘页，关闭的岗位归档至 README-archive.md，各公司监控状态记录在 STATUS.md。面向寻找印度科技实习的学生。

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

- GitHub Actions 定时抓取 160+ 家公司官方招聘页，无服务器无数据库
- 按 Software Engineering、Data & ML、Hardware & Silicon 等类别组织岗位条目
- Telegram 频道推送新岗位提醒，链接直达公司官方页面
- 提供 90 天关闭岗位归档与被监控公司健康状态文件 STATUS.md

## 适用场景

- 查找印度或远程-印度的科技公司实习岗位
- 通过 Telegram 及时获知新发布的实习信息
- 按公司类型（大厂/银行/初创等）浏览实习机会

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
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 115 --> 196
    line [121, 133, 137, 141, 145, 148, 149, 151, 153, 154, 155, 158, 159, 160, 166, 169, 174, 177, 178, 180, 185, 187, 190, 190]
```

2026-11-08 121 → 2026-12-06 190（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f08bad478a3a` · [字段定义](../../DATASET.md)*
