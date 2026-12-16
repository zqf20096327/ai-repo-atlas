# Sarthzk/internship-tracker

⭐ 222 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**面向印度学生的科技实习自动追踪清单与 Telegram 提醒**

通过 GitHub Actions 定时抓取 160+ 公司官方招聘页，筛选位于印度的技术类实习，与上次结果对比后将新岗位写入 data/listings.json 并重新生成本页面。无服务器无数据库，仓库本身即数据存储；官方 Telegram 频道 t.me/tech_internships 提供提醒。清单按软件工程、数据与 ML、量化、硬件、产品等分类展示，附 90 天已关闭岗位归档与被抓取公司健康状态的 STATUS.md。声明为非官方社区项目，链接指向公司官方页面，提示信息可能过期。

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

- GitHub Actions 定时抓取 160+ 公司官方招聘页并增量更新
- 筛选印度地区技术类实习并按类别分组展示
- Telegram 频道推送新岗位提醒
- 提供 STATUS.md 记录被抓取公司的监控健康状态

## 适用场景

- 查找印度或 remote-India 的科技实习岗位
- 通过 Telegram 及时获知新发布的实习
- 按公司类型与方向筛选适合的实习机会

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
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 145 --> 226
    line [151, 153, 154, 155, 158, 159, 160, 166, 169, 174, 177, 178, 180, 185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220]
```

2026-11-17 151 → 2026-12-16 220（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `96e7a7c1bd4a` · [字段定义](../../DATASET.md)*
