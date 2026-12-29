# webshark/siftlater

⭐ 12 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/webshark/siftlater) · [官网](https://siftlater.com) · 个人维护

**自托管的稍后读收件箱：Telegram 投递，AI 总结并按主题归档**

通过 Telegram 机器人接收链接或截图，用内容原语言生成摘要，按主题归档到私有网页收件箱；支持在聊天中按 Keep/Later/Done/Drop 决策、以自然语言检索已存内容、每天 9 点推送 1-3 条精选并对未读条目发最后通知后归档。部署在用户自己的 Vercel 账户上，可用编码代理按 SETUP-WITH-AN-AGENT.md 完成安装，需自备数据库、Telegram bot 与 AI key。数据可导出为 JSON/CSV，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按内容原语言生成摘要，支持 YouTube/TikTok/Spotify 等来源在页面内播放
- 目标驱动排序：在设置页写下目标后，每条摘要说明其与目标的关联及下一步
- 语义与关键词双检索，Postgres 全文搜索，pgvector 用于语义搜索
- JSON/CSV 全量导出，公共分享链接可展示摘要与视频字幕

## 适用场景

- 把刷到的链接丢进 Telegram 机器人，稍后在私有网页里按主题阅读
- 每天早晨收到一条与个人目标最相关的精选推送
- 用自然语言提问，从自己保存过的内容中获得回答

## 场景标签

`语义搜索` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3:  A self-hosted read-later inbox you fill from Telegram, summarized by AI.
> L12: Send a link or a screenshot to your Telegram bot. SiftLater reads it, summarizes it in its own language, says
> L70: 3. **An AI model.** Pick one provider with `SIFT_AI` and give it its key: the gateway (the default, no key needed o

## 星数曲线

```mermaid
xychart-beta
    title "webshark/siftlater 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 13
    line [3, 4, 6, 8, 9, 10, 11, 12, 12]
```

2026-12-02 3 → 2026-12-29 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `4388e25f9557` · [字段定义](../../DATASET.md)*
