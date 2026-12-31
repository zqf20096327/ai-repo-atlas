# Sarthzk/internship-tracker

⭐ 248 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**印度科技实习岗位自动追踪清单，附 Telegram 通知**

通过 GitHub Actions 定时抓取 190+ 家公司官方招聘页，筛出印度地区的技术类实习岗位，与上次快照比对后将新增职位写入 listings.json 并自动再生成 README 页面。仓库本身即数据库，无服务器无数据库；另有 t.me/tech_internships 频道推送新职位，90 天内关闭的职位归档至 README-archive.md，各公司监控状态记录在 STATUS.md。README 声明为非官方社区项目，链接指向公司官方招聘页，并提醒用户在公司官网核实后再投递。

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

- GitHub Actions 定时抓取 190+ 家公司招聘页并自动更新清单
- 无服务器无数据库，仓库即数据存储
- Telegram 频道推送新职位（唯一官方渠道 t.me/tech_internships）
- 按软件工程/Data & ML/量化/硬件/产品等类别组织职位

## 适用场景

- 查找印度及 remote-India 地区的科技公司实习机会
- 通过 Telegram 及时获知新发布的实习职位
- 按公司类型（大厂/银行/初创等）筛选实习岗位

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L12: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L14: New postings are saved to `data/listings.json` and this page is regenerated.

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 174 --> 254
    line [180, 185, 187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222, 228, 230, 232, 233, 234, 236, 237, 238, 240, 247, 248]
```

2026-12-02 180 → 2026-12-31 248（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e90e4401d73b` · [字段定义](../../DATASET.md)*
