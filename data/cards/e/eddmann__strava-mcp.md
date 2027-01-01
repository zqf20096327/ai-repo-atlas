# eddmann/strava-mcp

⭐ 10 · Python · MIT · 推送 2026-05-20 · [GitHub](https://github.com/eddmann/strava-mcp) · 个人维护

**让 LLM 通过 MCP 访问 Strava 运动数据的服务器**

基于 Model Context Protocol 的 Strava 集成服务器，提供 11 个工具（活动查询、运动员档案、路段、路线、训练分析 5 类）、1 个资源（运动员档案上下文）和 6 个提示模板，支持 GPX/TCX 路线导出与活动对比。通过 OAuth 连接用户 Strava 账号，支持 stdio 单用户本地部署（Claude Desktop、Cursor）与 HTTP 多用户部署（ChatGPT），会话令牌可存于内存或 DynamoDB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个工具覆盖活动、运动员、路段、路线、训练分析 5 类
- stdio 单用户与 HTTP 多用户两种部署模式
- OAuth 令牌自动刷新，会话存储支持内存或 DynamoDB
- 6 个内置 MCP 提示模板与运动员档案资源

## 适用场景

- 在 Claude Desktop 中用自然语言查询我的 Strava 活动
- 对比近几次跑步、分析比赛表现与训练趋势
- 将我的骑行路线导出为 GPX 文件

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) server for Strava integration. Access your activities, athlete stats, segments, and r
> L13: This MCP server provides 11 tools to interact with your Strava account, organized into 5 categories:

## 星数曲线

```mermaid
xychart-beta
    title "eddmann/strava-mcp 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9aa5c7d6a2da` · [字段定义](../../DATASET.md)*
