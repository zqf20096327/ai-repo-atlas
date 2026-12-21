# HelTi/daily-hot-api

⭐ 135 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/HelTi/daily-hot-api) · [官网](https://helti.github.io/daily-hot-api/) · 组织维护 · 中文 README

**自托管热榜聚合 API：60+ 平台热榜检索与 AI 简报生成**

基于 NestJS 的热榜聚合服务，抓取 60+ 平台热榜并定时持久化，提供历史查询、全文搜索、RSS 与 REST API；AI 部分包括每日深度简报生成、按栏目自定义的可视化简报工作流（取数→筛选→AI 提炼→投影）以及 X 帖子监控。依赖 MongoDB（历史数据）与 Redis（可选缓存），附管理后台与 npm CLI，支持 Docker/PM2 自托管，并内置供 Claude Code 等 agent 调用的 Agent Skill。工作流功能需显式开启且依赖 MongoDB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 60+ 平台热榜，支持历史存储、全文搜索与去重
- AI 生成每日简报与可视化编排的自定义简报工作流
- 内置 Agent Skill，供 Claude Code、Codex、Cursor 等直接查询
- npm CLI 一条命令启停，支持 Docker/PM2 自托管

## 适用场景

- 自建服务每日自动生成多平台热点简报供团队阅读
- 把多源榜单聚合为固定结构 JSON 供站点或 BI 消费
- 用自然语言向 AI agent 查询各平台热榜与历史热点

## 场景标签

`工作流自动化` `网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L3: 一个基于 NestJS 的每日热榜聚合与 AI 简报 API 服务：聚合 60+ 平台热榜并定时持久化，支持历史热点查询、RSS 订阅、X（Twitter）帖子监控，以及可视化编排的自定义简报工作流；内置管理后台与 CLI，可用 D
> L17: - 🤖 AI分析数据生成深度简报
> L290: 仓库内置了符合 Agent Skills 规范的 skill：`skills/daily-hot-api`。安装后，Claude Code、Codex、Cursor、Copilot、OpenCode、OpenClaw 等 age

## 星数曲线

```mermaid
xychart-beta
    title "HelTi/daily-hot-api 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-21"]
    y-axis "stars" 121 --> 136
    line [122, 129, 130, 131, 132, 134, 135]
```

2026-12-07 122 → 2026-12-21 135（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c0b32f521494` · [字段定义](../../DATASET.md)*
