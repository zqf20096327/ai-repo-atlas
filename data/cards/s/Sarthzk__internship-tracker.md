# Sarthzk/internship-tracker

⭐ 190 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**印度科技公司实习职位自动追踪清单，配 Telegram 提醒**

自动聚合 160+ 家印度科技公司（从大厂、银行到初创）官方招聘页的技术类实习职位，由 GitHub Actions 定时任务抓取、筛选印度地区职位并与上次结果比对去重，新职位写入 data/listings.json 并重新生成本页面。无服务器无数据库，仓库即数据源；提供 t.me/tech_internships 官方 Telegram 频道提醒，职位链接一律指向公司官方招聘页，另有 90 天内关闭职位的归档与监控健康状态文件。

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

- GitHub Actions 定时抓取 160+ 公司官方招聘页，无服务器架构
- 新职位存入 data/listings.json 并自动重新生成页面
- Telegram 官方频道推送提醒
- 按 Software Engineering / Data & ML / Hardware 等类别组织职位

## 适用场景

- 找印度或 remote-India 技术实习的学生按类别浏览最新职位
- 订阅 Telegram 频道获取新实习 openings 提醒
- 查看各公司招聘页监控状态（STATUS.md）判断职位源是否可用

## 场景标签

`网页抓取` `工作流自动化` `精选清单` · 领域:效率与自动化

## 证据(README 行号)

> L1: # India Tech Internships Tracker
> L10: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L13: There is no server and no database: this repository is the database.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5f18ab588f3c` · [字段定义](../../DATASET.md)*
