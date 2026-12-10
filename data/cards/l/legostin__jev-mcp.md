# legostin/jev-mcp

⭐ 10 · TypeScript · MIT · 推送 2026-10-30 · [GitHub](https://github.com/legostin/jev-mcp) · [官网](https://legostin.github.io/jev-mcp/) · 个人维护

**MCP 服务器：让 Claude Code 等 agent 用 JEV 模型驱动真实 Chrome**

jev-mcp 是一个 Model Context Protocol 服务器，配合 JEV（TypeSafe System One）决策模型，让 Claude Code、Codex 及其他 MCP 客户端驱动真实 Chrome 浏览器执行任务。JEV 以约 100 ms 延迟回答带类型的问题（元素定位、操作是否成功等），每条答案附校准置信度，低置信时通过会话频道、后台 watcher 或工具结果向 agent 提问。支持自有 Chrome 扩展与 headless Chromium 两种驱动模式，决策记录存入本地 SQLite，含不可逆操作确认、密钥隔离、域白名单等安全门。要求 macOS/Linux、Node ≥22.18 与 OpenRouter 或 TypeSafe API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JEV 约 100 ms 的类型化决策与校准置信度，按阈值触发 act/verify/ask
- Chrome 扩展与 headless Chromium 两种驱动模式，共用 CDP 引擎
- 每步决策写入本地 SQLite trace，支持回放与校准报告
- 不可逆操作强制确认，密钥参数与注入诱导文本不进入模型

## 适用场景

- 让 Claude Code/Codex 在真实网站上完成搜索、筛选、比价类任务
- CI 或后台作业中用 headless Chromium 跑浏览器自动化任务
- 需要人在环确认支付、下单等不可逆浏览器操作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **jev-mcp** is a Model Context Protocol (MCP) server that lets **Claude Code, Codex and any MCP-capable AI agent dr
> L60: - **MCP server for Claude Code, Codex, Cursor and other clients.** Async tasks that never block your agent.
> L88: - **Providers:** OpenRouter (`typesafe/jev-1.13`) or the official TypeSafe API (`jev-latest`), with optional failov

## 星数曲线

```mermaid
xychart-beta
    title "legostin/jev-mcp 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-09", "2026-12-10"]
    y-axis "stars" 4 --> 11
    line [5, 10, 10]
```

2026-10-18 5 → 2026-12-10 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `76ba3501d0e0` · [字段定义](../../DATASET.md)*
