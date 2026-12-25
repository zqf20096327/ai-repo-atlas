# nhdzTVlxb/ai-contest-hub

⭐ 10 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nhdzTVlxb/ai-contest-hub) · [官网](https://nhdzTVlxb.github.io/ai-contest-hub/) · 个人维护 · 中文 README

**面向参赛者的 AI 赛事聚合观测台：聚合奖金与算力信息**

一个每日自动同步的 AI 竞赛/黑客松聚合站点：并发抓取 13 个国内外平台（阿里云天池、DataFountain、Devpost、MLH 等）的公开数据，解析分名次奖金明细与算力供给条款，区分官方提供算力、API 即可、需自备算力三类。提供看板、对比表、截止月历三种视图，多维过滤、搜索、.ics 日程导出与本地追踪列表。抓取脚本纯 Python 3 标准库实现，无第三方依赖，由 GitHub Actions 每日同步输出 JSON 数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动解析一/二/三等奖等分名次奖金与获奖名额
- 按算力供给条款过滤「免自备算力」赛题
- 13 个国内外数据源每日 GitHub Actions 自动同步
- 抓取脚本纯 Python 3 标准库，零第三方依赖

## 适用场景

- 查找可报名的国内外 AI 竞赛与黑客松
- 筛选提供免费算力或官方算力支持的赛题
- 跟踪截止日期并导出日程提醒

## 场景标签

`精选清单` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: **全球 AI 赛事观测台 — 聚合国内外主流竞赛、黑客松、顶会赛题与算子优化挑战，自动拆解分名次奖金明细与算力供给门槛，每日自动同步。**
> L29: - **13 大国内外公开平台零依赖同步**：纯 Python 3 标准库并发抓取（无需安装第三方依赖或浏览器驱动），每日由 GitHub Actions 自动同步并输出 `data/competitions.json`，同时内置

## 星数曲线

```mermaid
xychart-beta
    title "nhdzTVlxb/ai-contest-hub 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `6a7285831f93` · [字段定义](../../DATASET.md)*
