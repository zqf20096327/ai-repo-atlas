# yxiy171866-boop/x-twikit-mcp

⭐ 43 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yxiy171866-boop/x-twikit-mcp) · 个人维护 · 中文 README

**为 MCP 客户端提供 X 平台 29 项操作工具的服务端**

基于 twikit 库实现的 Model Context Protocol 服务端，为 Claude Desktop、Cursor 等 MCP 客户端提供与 X (Twitter) 交互的 29 个工具，覆盖发推（含图片）、回复、引用、私信收发、用户资料读取、推文搜索、点赞转推、通知与趋势获取及优先账号追踪。通过浏览器 Cookie（auth_token 与 ct0）认证，所有工具返回结构化 JSON。需 Python 3.10+，git clone 后 pip 安装依赖运行。使用普通账号 Cookie 存在平台风控限额风险，README 列出错误码排查方式。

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

- 提供 29 个 MCP 工具，覆盖发推、检索、私信、社交互动与趋势发现
- 通过浏览器 Cookie 认证，无需申请官方 API
- 所有工具统一输出结构化 JSON，标注 success/failed 状态
- 支持优先关注账号名单及聚合抓取时间线

## 适用场景

- 在 Claude Desktop 中通过对话直接发布推文和回复评论
- 让 AI Agent 定时抓取指定账号的最新推文动态
- 通过 AI 搜索和汇总推文互动数据与私信

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: 本项目是基于 twikit 实现的 Model Context Protocol (MCP) 服务，专门为 AI 助手、大语言模型及各类 AI Agent 提供与 X (Twitter) 交互的能力。通过本服务，AI 能够自主调用工
> L15: 服务目前为 AI 助手提供以下 29 个 MCP 工具，按模块划分如下：
> L103: 环境要求：Python 3.10 及以上。

## 星数曲线

```mermaid
xychart-beta
    title "yxiy171866-boop/x-twikit-mcp 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 35 --> 44
    line [36, 37, 38, 39, 40, 41, 42, 43, 43]
```

2026-11-26 36 → 2026-12-25 43（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e2663301de2d` · [字段定义](../../DATASET.md)*
