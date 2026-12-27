# HelTi/daily-hot-api

⭐ 140 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/HelTi/daily-hot-api) · [官网](https://helti.github.io/daily-hot-api/) · 组织维护 · 中文 README

**给开发者的 60+ 平台热榜聚合与 AI 简报自托管 API**

基于 NestJS 的自托管服务：统一聚合 63 个平台实时热榜，通过 MongoDB 持久化历史数据并支持检索，Redis 可选缓存（缺失时降级内存）。AI 部分包括产业/A 股每日简报、多板块新闻简报、7 类节点可视化编排的简报工作流（AI 提炼须带引用编号），以及配置 OPENAI_API_KEY 后的单条热点解读。提供管理后台（默认关闭）、邮箱/飞书/钉钉/Telegram/Webhook 通知、X 帖子监控（需 SocialData API Key）、npm CLI 与 Agent Skill 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 63 个平台实时热榜，MongoDB 历史持久化与全文检索
- 7 类节点可视化编排简报工作流，AI 输出强制引用编号并契约校验
- npm CLI、Docker/PM2 部署，内置符合 Agent Skills 规范的 skill
- 管理后台支持 30 个配置项运行时热更新与 5 大通知渠道

## 适用场景

- 自托管一个聚合多平台热榜的 API 供应用读取
- 用可视化工作流定时生成并发布定制简报
- 在 Claude Code/Cursor 等 agent 中查询热榜与简报
- 监控指定 X 账号帖子并增量存档

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L7:  一个基于 NestJS 的每日热榜聚合与 AI 简报服务：聚合 63 个平台 实时热榜并持久化历史数据，内置可视化管理后台、自定义简报工作流、X 帖子监控、多渠道消息通知，以及开箱即用的 CLI 与 Agent Skill。
> L34: - 🔥 **多源实时热榜与历史归档**：统一聚合 63 个平台（综合、科技、财经、娱乐、国际）实时热榜；支持 Redis 缓存（不可用时降级内存）、MongoDB 历史持久化与 URL 去重、全文/条件检索、定时备份与 RSS 订
> L364: - **AI 与检索**：OpenAI 兼容 SDK · Tavily / DeepSeek Search API

## 星数曲线

```mermaid
xychart-beta
    title "HelTi/daily-hot-api 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27"]
    y-axis "stars" 121 --> 141
    line [122, 129, 130, 131, 132, 134, 135, 136, 140, 140]
```

2026-12-07 122 → 2026-12-27 140（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `9329f9ff2194` · [字段定义](../../DATASET.md)*
