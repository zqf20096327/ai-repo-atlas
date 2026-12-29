# xiaopeng66/ai-welfare-daily

⭐ 10 · Python · 推送 2026-12-27 · [GitHub](https://github.com/xiaopeng66/ai-welfare-daily) · [官网](https://xiaopeng66.github.io/ai-welfare-daily/) · 个人维护 · 中文 README

**聚合五个中文论坛 AI 中转站/公益站福利帖的每日静态页面**

自动抓取 linux.sb、baipiao.org、nodeloc.com 等站点的中转站/公益站/额度福利帖，每小时执行抓取、去重、按标题关键词打标，生成纯静态单文件页面发布到 GitHub Pages，无后端与数据库。页面提供近 24 小时/更早分区、按来源与分类筛选、匹配度与时间排序、重复帖折叠（×N 角标）、精选板块到期下架等机制。本地用 python3 运行 fetch.py 抓取与 generate.py 生成，更新管道含 Windows 计划任务、Hermes cron 与 GitHub Actions 三条链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每小时自动抓取、去重、按标题关键词自动打标
- 纯静态单文件页面，无 CDN/框架/外部依赖，可离线打开
- 重复帖折叠：同一福利多条帖只显示最新一条并标 ×N
- 三条更新链路：Windows 计划任务、Hermes cron、GitHub Actions

## 适用场景

- 查找各论坛新发布的 AI 中转站与公益站福利
- 按来源或分类自助筛选近期额度/抽奖/免费活动
- 本地运行抓取脚本复现页面生成流程

## 场景标签

`网页抓取` `精选清单` · 领域:效率与自动化

## 证据(README 行号)

> L3: 聚合七个中文论坛的 **AI 中转站 / 公益站 / 额度福利**帖，每小时自动抓取、去重、打标，生成一个纯静态页面发布到 GitHub Pages —— 无后端、无数据库、无人工。
> L39: - **纯静态单文件**：无 CDN、无框架、无外部依赖，可直接离线打开。

## 星数曲线

```mermaid
xychart-beta
    title "xiaopeng66/ai-welfare-daily 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-10-31", "2026-11-06", "2026-11-08", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 11
    line [4, 5, 4, 5, 10, 10]
```

2026-10-18 4 → 2026-12-29 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7529611daa75` · [字段定义](../../DATASET.md)*
