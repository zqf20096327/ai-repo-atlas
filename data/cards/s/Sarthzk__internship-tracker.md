# Sarthzk/internship-tracker

⭐ 199 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**面向印度学生的科技公司实习信息自动追踪与 Telegram 推送清单**

通过 GitHub Actions 定时任务抓取 160+ 公司官方招聘页，筛选位于印度的技术类实习，与上次抓取结果对比后保存到 data/listings.json 并重新生成本页面；按 Software Engineering、Data & ML 等类别展示岗位表格，附公司类型标签与发布天数。无服务器无数据库，仓库本身即数据存储。通过 Telegram 频道提供新岗位提醒；链接指向公司官方招聘页，90 天内关闭岗位归档至 README-archive.md。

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

- GitHub Actions 定时抓取 160+ 公司官方招聘页，无服务器运行
- 筛选印度地区技术类实习并与上次结果对比去重
- 按 Software Engineering / Data & ML / Hardware 等类别组织岗位表
- Telegram 频道提供新岗位提醒

## 适用场景

- 查找印度地区大厂与初创公司的技术实习岗位
- 通过 Telegram 及时获知新发布的实习
- 查看某公司招聘页面的监控健康状态

## 场景标签

`网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: An automatically updated list of **tech internships in India** (and remote-India) from the career
> L10: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L12: New postings are saved to `data/listings.json` and this page is regenerated.

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 136 --> 204
    line [141, 145, 148, 149, 151, 153, 154, 155, 158, 159, 160, 166, 169, 174, 177, 178, 180, 185, 187, 190, 192, 193, 199, 199]
```

2026-11-12 141 → 2026-12-11 199（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8447722b8192` · [字段定义](../../DATASET.md)*
