# Xquik-dev/tweetclaw

⭐ 98 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Xquik-dev/tweetclaw) · [官网](https://docs.xquik.com/guides/tweetclaw) · 组织维护

**给 OpenClaw agent 提供 X (Twitter) 搜索/抓取/发推能力的插件**

TweetClaw 是 OpenClaw 的 X (Twitter) 数据 API 插件与 Twitter 机器人工具：提供推文按日期搜索、抓取、关注者导出、账号与关键词监控、发推与回复等能力，读取走 Xquik 托管的 REST/MCP 接口，写操作连接已登录的 X 账号且每次写动作需人工批准。计费按量（每条结果 $0.00015），支持 API key 预付、MPP/USDC 直付与访客钱包。插件经 ClawHub/npm 安装，另提供 SKILL.md 与 4 个命令（/xstatus、/xtrends 等）。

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

- 搜索/抓取推文、导出关注者、监控账号与关键词、发推回复
- 双工具设计：本地免费目录 `explore` 与计费调用 `tweetclaw`，写操作逐次审批
- 三种付费方式：Xquik API key 预付、MPP HTTP 402（Tempo USDC）、预付访客钱包
- 支持 ClawHub/npm/Skills.sh 安装与版本固定，含 MCP 远程接入端点

## 适用场景

- 让 agent 无 X 开发者账号运行高级搜索并抓取推文
- 导出指定账号的关注者/关注列表
- 为账号配置带人工审批的发推与 DM 自动回复
- 监控关键词并生成趋势报告

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L6: TweetClaw brings the Xquik X (Twitter) data API and Twitter scraper to OpenClaw, documented at docs.xquik.com.
> L133: TweetClaw is an OpenClaw plugin, not an MCP server.
> L135: Code Mode loads 4 tools (`docs`, `search`, `execute`, and `whoami`) to keep agent context small.

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/tweetclaw 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-16", "2026-12-24"]
    y-axis "stars" 96 --> 99
    line [97, 98, 98]
```

2026-11-25 97 → 2026-12-24 98（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1008d3180647` · [字段定义](../../DATASET.md)*
