# Xquik-dev/tweetclaw

⭐ 99 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Xquik-dev/tweetclaw) · [官网](https://docs.xquik.com/guides/tweetclaw) · 组织维护

**给 OpenClaw 接入 X (Twitter) 数据 API 的插件与机器人**

TweetClaw 是 OpenClaw 的 Twitter 插件、技能与机器人，将 OpenClaw 连接到 Xquik 的 X (Twitter) 数据 API，支持推文搜索、时间线读取、粉丝导出、账号/关键词监控与经审批的发帖。公共读取无需 X 开发者账号，写入操作需连接 X 账号并逐次审批。计费通过 Xquik API key 预付积分、MPP HTTP 402 按次支付或预付费访客钱包完成；提供本地 explore 目录搜索工具与 3 个斜杠命令。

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

- 推文搜索、时间线读取、粉丝/关注列表导出、账号与关键词监控
- 写入操作（发帖、回复、DM）逐次审批，写请求要求 idempotencyKey
- 三种付费方式：API key 预付积分、MPP 直付（Tempo USDC）、预付费访客钱包
- 以 OpenClaw 插件、SKILL.md 技能包与远程 MCP 端点三种方式提供

## 适用场景

- 让 agent 用自然语言搜索和抓取推文并导出为 JSON
- 监控指定账号或关键词并通过签名 webhook 接收告警
- 经人工审批的自动化发帖与回复流程
- 在 OpenClaw 之外通过 REST 或 MCP 端点按次读取 X 数据

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: TweetClaw is an OpenClaw Twitter plugin, OpenClaw Twitter skill, and OpenClaw Twitter bot that connects OpenClaw to 
> L107: TweetClaw is an OpenClaw plugin, not an MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/tweetclaw 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 96 --> 100
    line [97, 98, 99, 99]
```

2026-12-02 97 → 2027-01-01 99（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `cc2527c66d96` · [字段定义](../../DATASET.md)*
