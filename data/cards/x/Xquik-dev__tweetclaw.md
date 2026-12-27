# Xquik-dev/tweetclaw

⭐ 98 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Xquik-dev/tweetclaw) · [官网](https://docs.xquik.com/guides/tweetclaw) · 组织维护

**OpenClaw 的 X (Twitter) 数据插件与机器人**

TweetClaw 将 Xquik 的 X (Twitter) 数据 API 和爬虫接入 OpenClaw，支持按日期搜索推文、抓取推文、导出关注者列表、监控账号与关键词，以及发推（写入需逐次审批）。读取按结果计费（每条 $0.00015），在 Xquik 自有基础设施上运行，无需 X 开发者账号。通过 openclaw plugins install 安装，支持 ClawHub、npm、版本固定、Nix 模式及 Skills.sh 技能安装。提供 explore 本地目录工具与 tweetclaw 调用工具，另有 MCP 端点供远程客户端使用。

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

- 提供推文搜索、抓取、关注者导出、账号监控与发推能力
- 写入、DM 回复等操作需逐次审批（双门控信任模型）
- 支持预付额度、MPP 机器支付协议（Tempo USDC）与访客钱包三种付费方式
- 提供免费本地 API 目录搜索工具 explore 与 MCP 端点

## 适用场景

- 让 OpenClaw agent 自然语言搜索和抓取推文
- 导出 X 账号的关注者/关注列表
- 自动回复和发推且每次写入需人工确认
- 监控指定账号或关键词并接收提醒

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L6: TweetClaw brings the Xquik X (Twitter) data API and Twitter scraper to OpenClaw, documented at docs.xquik.com.
> L25: openclaw plugins install clawhub:@xquik/tweetclaw

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/tweetclaw 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-16", "2026-12-27"]
    y-axis "stars" 96 --> 99
    line [97, 98, 98]
```

2026-11-28 97 → 2026-12-27 98（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `abfc6291afc2` · [字段定义](../../DATASET.md)*
