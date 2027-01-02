# Sarthzk/internship-tracker

⭐ 250 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Sarthzk/internship-tracker) · [官网](https://t.me/tech_internships) · 个人维护

**为印度学生聚合 190+ 公司技术实习信息并推送 Telegram 通知**

通过 GitHub Actions 定时抓取 190+ 家公司的官方招聘页，筛选位于印度的技术类实习岗位，与上次结果比对后写入 listings.json 并重新生成页面；无服务器、无数据库，仓库本身即数据。新岗位推送到 Telegram 频道，链接均指向公司官方页面；超过 90 天的条目标记警示并不再推送。README 未说明抓取中是否使用 LLM。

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

- GitHub Actions 定时抓取 190+ 公司官方招聘页，无服务器无数据库
- 按 Software Engineering / Data & ML / Quant 等类别组织岗位列表
- 新岗位自动推送到 Telegram 频道 t.me/tech_internships
- 附 90 天已关闭岗位存档与被监控公司健康状态 STATUS.md

## 适用场景

- 查找印度地区大厂与初创公司的在招技术实习
- 订阅 Telegram 通知获取新发布的实习岗位
- 核对岗位是否仍有效并跳转到官方页面申请

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: An automatically updated list of **tech internships in India** (and remote-India) from the career
> L12: A GitHub Actions job checks each company's official career page on a schedule, keeps only
> L14: New postings are saved to `data/listings.json` and this page is regenerated.

## 星数曲线

```mermaid
xychart-beta
    title "Sarthzk/internship-tracker 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 181 --> 254
    line [187, 190, 192, 193, 199, 202, 207, 210, 214, 220, 222, 228, 230, 232, 233, 234, 236, 237, 238, 240, 247, 248, 248]
```

2026-12-04 187 → 2027-01-02 248（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `51b4036dfc99` · [字段定义](../../DATASET.md)*
