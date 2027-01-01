# tballochi/daily-briefing

⭐ 10 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tballochi/daily-briefing) · 个人维护

**每天早晨用邮件发送 AI 撰写的个性化新闻简报的 agent**

一个运行在 GitHub Actions 上的自动化 agent：每天按用户在 config.yaml 中指定的主题执行 Tavily 网络搜索，用 Groq 模型从真实搜索结果原文撰写报纸风格的摘要邮件（含来源链接、单词/引语），经 Gmail SMTP 投递。通过 URL 与标题的去重历史避免重复推送，模型支持 fallback 链以应对模型下线，提供 --dry-run 预览模式。限制：依赖 Groq/Tavily/GitHub Actions 三个免费额度，定时需外部 cron 服务触发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全流程免费运行：Groq + Tavily + GitHub Actions 免费额度，无需服务器
- 基于真实搜索结果的摘要，未出现在搜索结果中的 URL 会被丢弃
- URL+标题双重去重历史（data/history.json 提交回仓库）
- 模型可配置并带 fallback 链，应对提供商模型退役

## 适用场景

- 每天早晨在邮箱收到自己关注主题的新闻摘要
- 跟踪金融、气候或行业新闻而不刷信息流
- 作为学习 agent + GitHub Actions 自动化的模板项目

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: While you were asleep, an agent searched the web on your topics, threw out the filler,
> L54: 1. **Researches.** Runs live web searches across *your* topics, judges the results, and
> L63:  A free cron service posts to GitHub Actions at 08:00. The runner checks out the repo, runs the agent against Tavil

## 星数曲线

```mermaid
xychart-beta
    title "tballochi/daily-briefing 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dc7dc42846ad` · [字段定义](../../DATASET.md)*
