# deprecations/deprecations-rss

⭐ 22 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/deprecations/deprecations-rss) · [官网](http://deprecations.info/) · 个人维护

**汇总主流 AI 提供商模型弃用公告的 RSS/JSON 数据源**

通过 GitHub Actions 每日抓取 OpenAI、Anthropic、Google、AWS Bedrock、Cohere、Groq、xAI、Azure、Fireworks 等提供商的弃用公告页面，提取模型 ID、关闭日期等元数据，以 RSS Feed、JSON Feed 和原始 JSON 三种格式发布，无需认证或 API key。README 另给出 Feedly 订阅、邮件/Slack/Discord 通知及自动建 GitHub Issue 的示例代码；本地抓取器运行要求 Python 3.14（uv 安装）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日定时抓取 9+ 提供商的弃用页面并提取元数据（模型 ID、关闭日期）
- RSS/JSON Feed/原始 JSON 三种格式，无需认证与 API key
- 提供 Python/TypeScript/Shell/Ruby 的自动化工作流示例（邮件、Slack、Discord、GitHub Issue）

## 适用场景

- 在 Feedly 等阅读器订阅以跟踪所用模型的下线日期
- 接 CI 流程，在依赖模型即将下线时自动建 Issue 提醒
- 给团队配置邮件或 Slack/Discord 的弃用通知

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: Never miss an AI model shutdown again. Track AI model deprecation announcements
> L28: We check these pages daily:
> L52: 1. GitHub Actions runs daily at 2 AM UTC

## 星数曲线

```mermaid
xychart-beta
    title "deprecations/deprecations-rss 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-30", "2026-12-31"]
    y-axis "stars" 17 --> 23
    line [18, 19, 20, 21, 22, 22]
```

2026-12-02 18 → 2026-12-31 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `98b122915b65` · [字段定义](../../DATASET.md)*
