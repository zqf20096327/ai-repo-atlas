# Xquik-dev/tweetclaw

⭐ 99 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Xquik-dev/tweetclaw) · [官网](https://docs.xquik.com/guides/tweetclaw) · 组织维护

**为 OpenClaw 提供 X (Twitter) 数据 API 的插件**

TweetClaw 将 Xquik 的 X (Twitter) 数据 API 与爬取能力接入 OpenClaw，作为插件与技能发布：支持按日期搜索推文、抓取推文与用户资料、导出关注者列表、监控账号关键词，以及经人工逐次批准后发推与回复。读取按量计费（每条结果 $0.00015），支持 API key 预付、MPP HTTP 402 按次支付与预付游客钱包三种付费方式；写操作通过工具暴露开关与逐次审批两道门控。另提供独立于插件的 MCP 接入端点。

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

- OpenClaw 插件形式安装：openclaw plugins install clawhub:@xquik/tweetclaw
- 写操作需逐次审批，工具需加入 tools.alsoAllow 才启用
- 三种付费路径：预付 API key、MPP USDC 按次支付、游客钱包
- 免费本地 explore 目录可在无网络下检索可用 API 路由

## 适用场景

- 让 OpenClaw 代理按日期搜索并整理推文
- 批量导出某账号的关注者名单
- 经审批后自动回复或发布推文
- 通过 MCP 端点在远程客户端调用 X 数据 API

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L6: TweetClaw brings the Xquik X (Twitter) data API and Twitter scraper to OpenClaw, documented at docs.xquik.com.
> L8: Use this OpenClaw Twitter plugin and OpenClaw X (Twitter) skill by Xquik.
> L25: openclaw plugins install clawhub:@xquik/tweetclaw

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/tweetclaw 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-31"]
    y-axis "stars" 96 --> 100
    line [97, 98, 99]
```

2026-12-01 97 → 2026-12-31 99（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c1c28de8f6b5` · [字段定义](../../DATASET.md)*
