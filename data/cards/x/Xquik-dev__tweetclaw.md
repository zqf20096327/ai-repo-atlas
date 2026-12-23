# Xquik-dev/tweetclaw

⭐ 98 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Xquik-dev/tweetclaw) · [官网](https://docs.xquik.com/guides/tweetclaw) · 组织维护

**给 OpenClaw 用的 X (Twitter) 数据与机器人插件**

TweetClaw 将 Xquik 的 X (Twitter) 数据 API 与抓取服务以 OpenClaw 插件形式接入：按日期搜索推文、抓取推文、导出关注者、发推/回复、监控账号与关键词并推送 webhook。公共读取按结果计费（$0.00015/条），无需 X 开发者账号，仅需 Xquik API key 或 MPP/USDC 按次支付；写入、私信回复与账号操作需逐次审批。插件含免费本地目录工具 `explore`，另提供 MCP 端点与 npm/ClawHub/skills.sh 多种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需 X 开发者账号即可执行 X 高级搜索与抓取
- 写入/私信/账号操作经 OpenClaw 双门控（工具暴露 + 逐次审批）
- MPP HTTP 402 以 Tempo USDC 无账号按次支付固定价格路由
- 带轮询监控（60 秒）与签名 webhook 事件推送

## 适用场景

- 让 agent 用自然语言搜索推文并导出账号关注者
- 经审批后自动回复、发推与监控关键词告警
- 无 X 开发者账号时以按次付费方式读取推文数据

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L6: TweetClaw brings the Xquik X (Twitter) data API & Twitter scraper to OpenClaw.
> L133: TweetClaw is an OpenClaw plugin, not an MCP server.
> L22: ## Install the OpenClaw Twitter plugin

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/tweetclaw 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-16", "2026-12-23"]
    y-axis "stars" 96 --> 99
    line [97, 98, 98]
```

2026-11-24 97 → 2026-12-23 98（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `798b9d078d6c` · [字段定义](../../DATASET.md)*
