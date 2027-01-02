# webshark/siftlater

⭐ 12 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/webshark/siftlater) · [官网](https://siftlater.com) · 个人维护

**自托管读后稍后看应用：Telegram/WhatsApp 保存链接并由 AI 摘要归档**

用户通过 Telegram 或 WhatsApp 发送链接或截图，系统按页面原语言生成摘要、按主题归档，每天早晨推送 1-3 条精选，并支持在聊天中用按钮标记 Favorite/Later/Done。提供 33 种按内容类型的富化（菜谱清单、地图、职位信息等），网站支持按词语与语义搜索。部署途径三种：Vercel 一键部署按钮、编码代理协助、Docker Compose（自带 Postgres 与定时任务）。需自备数据库与 AI key；另提供可选 MCP server 供助手读取已保存内容。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发送链接/截图即按原文语言生成摘要并按主题归档
- 每日 09:00 推送 1-3 条精选，三周未读自动转 Archive
- 33 种内容类型富化：菜谱、城市指南、职位、教程等
- 支持 Telegram/WhatsApp 卡片内按钮与表情回复操作

## 适用场景

- 把散落在书签和自聊天里的链接集中到自托管收件箱
- 早晨通过聊天机器人回顾并挑选值得读的内容
- 在外卖菜谱、职位帖等具体页面类型上获得结构化清单
- 通过 MCP 让 ChatGPT 等助手检索自己的保存库

## 场景标签

`聊天机器人` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L3:  A self-hosted read-later inbox you fill from Telegram or WhatsApp, summarized by AI.
> L12: Send a link or screenshot on Telegram or WhatsApp. SiftLater summarizes it, files it by topic and brings back
> L160: 3. **An AI model.** Pick one provider with `SIFT_AI` and give it its key: the gateway (the default, no key needed 

## 星数曲线

```mermaid
xychart-beta
    title "webshark/siftlater 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 13
    line [3, 4, 6, 8, 9, 10, 11, 12, 12]
```

2026-12-04 3 → 2027-01-02 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `269e1bae5df8` · [字段定义](../../DATASET.md)*
