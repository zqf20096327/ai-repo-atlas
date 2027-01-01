# guo-yichen/news-summary

⭐ 15 · Python · 推送 2026-12-30 · [GitHub](https://github.com/guo-yichen/news-summary) · 个人维护 · 中文 README

**个人 AI 资讯自动日报：聚合信息源生成结构化简报**

运行于 GitHub Actions 的每日自动化流水线：抓取 RSS、Substack、YouTube 字幕、Twitter 时间线、Newsletter 等 30+ 种信息源，跨日去重并过滤 30 天前旧文，调用 LLM（默认 kimi-k3）生成含要点、bullet points 与来源明细的结构化简报，支持中/英/双语输出，投递到 Notion 页面、HTML 邮件与 Telegram（未测试）。Fork 仓库并配置 Secrets 即可运行，无需自有服务器；生成失败会在保存前中止任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 种信息源：RSS/YouTube 字幕/Twitter 时间线/Newsletter 等
- 调用 LLM 生成结构化简报，支持中英双语输出
- GitHub Actions 每日定时运行，无需服务器
- 投递 Notion、HTML 邮件与 Telegram

## 适用场景

- 每天自动汇总我关注的 AI 资讯到邮箱
- 把多个信息源的更新同步到 Notion 数据库
- 给团队订阅号自动推送双语日报

## 场景标签

`工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: An automated pipeline that aggregates your personal information sources every day, uses Claude AI to generate a stru
> L16: |**Claude AI summaries**|Structured digest with highlights, bullet points, and source-by-source breakdown|✅|
> L95: The summarizer uses `kimi-k3` by default. Override it with the `KIMI_MODEL`

## 星数曲线

```mermaid
xychart-beta
    title "guo-yichen/news-summary 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `365313954564` · [字段定义](../../DATASET.md)*
