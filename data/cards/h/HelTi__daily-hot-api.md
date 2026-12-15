# HelTi/daily-hot-api

⭐ 132 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/HelTi/daily-hot-api) · [官网](https://helti.github.io/daily-hot-api/) · 个人维护 · 中文 README

**给开发者与站长：聚合 60+ 平台热榜并生成 AI 每日简报的自托管 API**

基于 NestJS 的热榜聚合服务：抓取知乎、bilibili、百度等 60+ 平台热榜并定时持久化，提供热榜查询、历史检索、全文搜索与 RSS 交付；可调用 OpenAI 兼容模型接口生成每日简报，并通过可视化画布编排「取数→筛选→AI 提炼→投影」的自定义简报工作流。可选管理后台（需 MongoDB）支持 17 项运行时配置与定时调度，X 帖子监控需 SocialData Key。提供 npm CLI、Docker 镜像与 Agent Skill，可被 Claude Code 等 agent 直接调用。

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

- 聚合 60+ 平台热榜，支持历史存储与全文搜索
- AI 生成深度简报与可视化编排的自定义简报工作流（7 类节点画布）
- 内置管理后台：17 个配置项在线调整与定时任务调度
- 提供 npm CLI、Docker 部署与 Agent Skill（Claude Code/Codex/Cursor 可调用）

## 适用场景

- 自托管一个多平台热榜 API 供站点或机器人消费
- 让 AI 每天自动出刊团队晨报或行业雷达简报
- 维护 X 公开账号帖子的本地存档与只读浏览
- 把热榜数据归档为固定结构 JSON 供 BI 使用

## 场景标签

`工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: 一个基于 NestJS 的每日热榜聚合与 AI 简报 API 服务：聚合 60+ 平台热榜并定时持久化，支持历史热点查询、RSS 订阅、X（Twitter）帖子监控，以及可视化编排的自定义简报工作流；内置管理后台与 CLI，可用 D
> L17: - 🤖 AI分析数据生成深度简报
> L20: - 🧭 自定义简报工作流（0.5.0 新增）：用内置模板与可视化画布编排「取数 → 筛选 → AI 提炼 → 投影」，按栏目自己的计划生成结构化简报，交付公开阅读页 `/feeds` 与版本化 JSON API `/api/fee

## 星数曲线

```mermaid
xychart-beta
    title "HelTi/daily-hot-api 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 121 --> 133
    line [122, 129, 130, 131, 132, 132]
```

2026-12-07 122 → 2026-12-15 132（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2f38e4bad279` · [字段定义](../../DATASET.md)*
