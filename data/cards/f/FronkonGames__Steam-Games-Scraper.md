# FronkonGames/Steam-Games-Scraper

⭐ 173 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/FronkonGames/Steam-Games-Scraper) · [官网](https://fronkongames.github.io/) · 个人维护

**通过 Steam Web API 抓取全部游戏信息并存为 JSON 的采集脚本**

Python 脚本，调用 Steam Web API 获取超过 14 万个应用 ID，抓取已发布游戏数据并保存为 JSON，另从 SteamSpy 采集补充数据。支持增量更新、按最早检查时间刷新旧条目、批量抓取 AI 生成内容声明字段，以及 JSON 转 CSV。需用户自备 Steam API Key 写入 .env；内置 1.5 秒请求间隔、指数退避重试与自动保存。仅保存正价发售且开发者字段非空的游戏，DLC、试玩版等写入 discarded.json。作者用它生成公开的 Steam Games Dataset。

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

- 抓取 Steam Web API 与 SteamSpy 双源数据，输出 JSON 并可转 CSV
- 增量机制：新建 applist.json、跳过已存条目、discarded/notreleased 分类记录
- 每轮批量更新各游戏的 AI 生成内容披露字段（100 个/次请求）
- 速率限制适配：默认 1.5 秒间隔、指数退避、429 遵循 Retry-After

## 适用场景

- 为游戏行业分析或机器学习训练构建 Steam 游戏数据集
- 定期刷新游戏价格、评测、玩家人数等会过期的字段
- 筛选带有 AI 生成内容声明的 Steam 游戏

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: Extract information from all games published in Steam thanks to its Web API, and store it in JSON format. It also co
> L3: I used this code to generate these dataset: 'Steam Games Dataset'.
> L65: 3. Updates the **AI generated content disclosure** of all games (in batches of 100, it takes a few minutes).

## 星数曲线

```mermaid
xychart-beta
    title "FronkonGames/Steam-Games-Scraper 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 167 --> 174
    line [170, 169, 168, 169, 170, 171, 172, 173, 173]
```

2026-11-26 170 → 2026-12-25 173（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5bc2307b26c3` · [字段定义](../../DATASET.md)*
