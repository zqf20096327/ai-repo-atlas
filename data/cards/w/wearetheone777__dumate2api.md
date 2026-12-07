# wearetheone777/dumate2api

⭐ 71 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/wearetheone777/dumate2api) · [官网](https://github.com/wearetheone777/dumate2api#readme) · 个人维护 · 中文 README

**把五个上游服务转成 OpenAI/Anthropic/Google 兼容 API 的网关**

Node 实现的 API 网关：将百度搭子、千问办公、TRAE Work、Qoder、WorkBuddy 五条上游通道统一转换为 OpenAI / Anthropic / Google 兼容协议（含 Responses 线格式），供 Codex CLI、Claude Code、cc-switch 等客户端调用，靠模型名前缀分流，未知前缀返回 400。附带网页管理端（账号、签到、积分、请求日志）与 MCP stdio / CLI 形态。网关只用 Node 内置模块；桌面后端链路仅 Windows 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五条上游通道转三协议兼容 API，含 Codex CLI 0.155+ 的 responses 格式
- 模型名前缀显式路由，未知前缀直接 400 不静默回落
- 深色控制台管理账号、签到、积分明细与请求埋点
- 另提供 MCP stdio 与 CLI 两种不经 HTTP 的使用形态

## 适用场景

- 让 Codex CLI / Claude Code 通过本地网关调用多个上游通道
- 统一管理多账号的签到、积分与用量统计
- 在 Claude Desktop 等宿主中以 MCP stdio 方式接入

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **五条上游 → 三协议网关（含 Responses）。** 把百度搭子（DuMate）、千问办公、TRAE Work、Qoder、WorkBuddy 统一转成 **OpenAI / Anthropic / Google 兼容 A
> L28: - **网关零第三方依赖** —— 只用 Node 内置模块（`playwright-core` 仅管理端浏览器登录器使用）

## 星数曲线

```mermaid
xychart-beta
    title "wearetheone777/dumate2api 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 10 --> 76
    line [15, 22, 23, 24, 31, 34, 39, 40, 41, 42, 43, 45, 48, 54, 55, 59, 60, 62, 68, 69, 70, 71, 71]
```

2026-11-07 15 → 2026-12-07 71（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c03cad3ed6ba` · [字段定义](../../DATASET.md)*
