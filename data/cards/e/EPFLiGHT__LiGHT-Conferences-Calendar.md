# EPFLiGHT/LiGHT-Conferences-Calendar

⭐ 17 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/EPFLiGHT/LiGHT-Conferences-Calendar) · [官网](https://conferences.light-laboratory.org/) · 组织维护

**全球健康/人道/AI 会议与截稿日历：倒计时、ICS 导出、Slack 提醒**

面向全球健康与人道响应领域的会议事件追踪站点，收录学术会议、行业峰会与 workshop，提供时区感知倒计时、日历视图、搜索过滤、ICS 导出与 Slack 机器人提醒（截止前 30/7/3 天 DM）。无数据库，数据以 YAML 编写并静态部署，浏览器端解析；两个每月 GitHub Action 分别经 OpenReview API 与 LLM 抓取（OpenAI 模型抽取日期，须附原文引句并在 PR 中校验）更新截止日期，第三个 Action 发现新事件；同步只通过人工合并的 PR 写入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 数据 + 静态部署，无数据库，CI 校验 schema
- OpenReview API 月度自动同步 13 个 ML/健康会议截止日期
- LLM 抓取会议网站日期，每个日期须附原文引句校验
- Slack bot 支持每日摘要、slash 命令与 DM 提醒

## 适用场景

- 追踪 NeurIPS/CVPR 等会议的投稿截止日期
- 在 Slack 中接收截止日期倒计时提醒
- 查找全球健康与人道领域的峰会与活动

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **Discover conferences and events relevant to global health and humanitarian response. Track opportunities, key date
> L137: Most health conferences are not on OpenReview, so a second monthly Action (`pnpm sync:llm`) fetches each
> L138: venue's important-dates page and asks an OpenAI model to pull out the deadlines, registration and

## 星数曲线

```mermaid
xychart-beta
    title "EPFLiGHT/LiGHT-Conferences-Calendar 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d5757f507173` · [字段定义](../../DATASET.md)*
