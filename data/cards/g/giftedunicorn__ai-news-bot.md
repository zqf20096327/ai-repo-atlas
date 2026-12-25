# giftedunicorn/ai-news-bot

⭐ 29 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/giftedunicorn/ai-news-bot) · [官网](https://giftedunicorn.github.io/ai-news-bot/) · 个人维护 · 中文 README

**自动生成多语言 AI 新闻摘要并通过邮件等渠道推送的机器人**

基于 Python 的自动化新闻摘要工具：从 RSS 源抓取真实新闻（含 36Kr、机器之心等中文源），可选启用 DuckDuckGo 网页搜索，调用用户自选的 LLM 生成摘要并转为 HTML 邮件，通过 Gmail SMTP、Webhook、Slack、Telegram、Discord 推送。支持 13+ 输出语言与 9 个预置提示词模板，默认通过 GitHub Actions 每日定时运行，也可本地以 .env 配置手动运行。使用需自备 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 5 个 LLM 提供商（Claude/DeepSeek/Gemini/Grok/OpenAI）切换
- 从 RSS 源抓取真实新闻，内置中文 AI 新闻源
- 13+ 输出语言与 9 个预置提示词模板
- GitHub Actions 定时运行，无需服务器部署

## 适用场景

- 每天自动收到一封 AI 行业新闻摘要邮件
- 生成中文或多种语言的 AI 资讯简报
- 把新闻摘要同时推送到 Slack/Telegram/Discord 频道

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L29: - **AI-Powered News Generation**: Generate comprehensive AI news digests using your preferred LLM provider
> L35: - **Multiple Notification Channels**: Supports email (Gmail SMTP), webhook, Slack, Telegram, and Discord notificati

## 星数曲线

```mermaid
xychart-beta
    title "giftedunicorn/ai-news-bot 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-25"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-26 28 → 2026-12-25 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7c2a72797d99` · [字段定义](../../DATASET.md)*
