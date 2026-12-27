# 0xzerolight/topic_watch

⭐ 18 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/0xzerolight/topic_watch) · 个人维护

**自托管新闻监控器，仅在新信息出现时通知**

自托管的新闻监控工具：用户定义主题后，按计划抓取 RSS/自动新闻源（Bing News/Google News，可选 Exa 语义搜索），将新文章与该主题的滚动知识状态对比，由 LLM 判断是否确有新信息，仅在有新信息时推送带摘要与来源的通知。通过 LiteLLM 接入任意 LLM（BYOK 或本地 Ollama），数据存 SQLite，经 Apprise 支持 100+ 通知渠道。无内置登录认证，默认仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 对比知识状态做新颖性检测，仅推送真正新信息
- 经 LiteLLM 支持 OpenAI/Anthropic/Gemini/Groq/Ollama 等任意 LLM
- Apprise 集成 100+ 通知服务（Discord/Slack/Telegram/ntfy 等）
- 重要度评分 1-5、知识历史 diff 时间线、数据导出与 OPML 导入

## 适用场景

- 自托管追踪某技术或事件的新闻，只在有实质新进展时收到通知
- 聚合多个 RSS 源并过滤同一事件的重复报道
- 用本地 Ollama 免费运行不联网的监控流程

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: Self-hosted news monitor that only notifies on genuinely new info.
> L115: - Support for any LLM via LiteLLM - OpenAI, Anthropic, Gemini, Groq, and more. BYOK, or run free and local with Ol
> L138: 3. An LLM decides if anything is actually new.

## 星数曲线

```mermaid
xychart-beta
    title "0xzerolight/topic_watch 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-27"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-28 17 → 2026-12-27 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ab834e21a8c0` · [字段定义](../../DATASET.md)*
