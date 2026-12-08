# Thysrael/Horizon

⭐ 15,775 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Thysrael/Horizon) · [官网](https://www.horizon1123.top) · 个人维护 · 中文 README

**AI 新闻雷达：聚合多源信息，生成中英文每日简报**

面向个人读者的信息聚合流水线：采集 Hacker News、RSS、Reddit、Telegram、X、GitHub、OpenBB 等 10 类来源，用户以 profile 定义编辑规则（纳入标准、评分阈值、去重与输出侧重），由 LLM 评分过滤、总结并补充网页背景与社区讨论，产出中英文 Markdown 简报。支持 CLI 运行或经 MCP Server 让 AI 助手调用各阶段，投递渠道含 GitHub Pages、邮件（SMTP/IMAP）、Webhook（飞书/钉钉/Slack/Discord）与微信 iLink Bot。twitter 源的 Playwright 浏览器未包含在 Dockerfile 内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 类来源聚合，profile 定义各内容的评分标准与输出形式
- 类目配额与总条数上限控制简报长度平衡
- MCP Server 支持 AI 助手调用流水线各阶段
- 交互式向导根据兴趣自动生成 config.json

## 适用场景

- 每天自动收到符合个人兴趣的中英文科技新闻简报
- 跟踪工程博客获取背景、方案与可落地要点
- 把简报推送到飞书/微信等已有工作渠道

## 场景标签

 · 领域:信息聚合/内容工具

## 证据(README 行号)

> L26: 📡 Your own AI-powered news radar. Generates daily briefings in English & Chinese. | 构建你专属的 AI 新闻雷达
> L60: - **📡 Bring Your Sources Together** — Follow RSS, Hacker News, Reddit, Telegram, X, GitHub, financial news, and mor
> L85: **Profiles define the treatment; runtime settings reflect your reading preferences.** Each item routes to one profi

## 星数曲线

```mermaid
xychart-beta
    title "Thysrael/Horizon 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 12828 --> 16011
    line [13093, 13388, 13700, 13947, 14061, 14256, 14425, 14496, 14537, 14713, 14801, 14861, 14884, 14918, 15055, 15138, 15158, 15178, 15193, 15414, 15486, 15564, 15633, 15669, 15728, 15746, 15746]
```

2026-11-08 13,093 → 2026-12-08 15,746（+2,653）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `9f9d1215217c` · [字段定义](../../DATASET.md)*
