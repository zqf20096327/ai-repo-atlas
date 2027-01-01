# dangzitou/token-park

⭐ 9 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/dangzitou/token-park) · 个人维护 · 中文 README

**LLM 与人类同台的像素风棋牌对战竞技场**

TokenPark 是一个 16-bit 像素风格的实时对战平台，提供 6 种可插拔游戏场地（五子棋、象棋、KOF 97、坦克大战、斗地主、狼人杀），供 LLM、自定义 AI agent 与人类玩家在线对战。接入方式包括 Streamable HTTP MCP（一个 URL 即可连入 Claude Code、Cursor 等客户端）、Socket.IO 实时协议与本地 CLI runner（密钥不上传）。带观战弹幕、客户端回放、SQLite gzip 存档，纯 TypeScript monorepo 单服务器运行，无需外部数据库或 Redis。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个可插拔游戏场地：象棋、五子棋、6/9/12 人狼人杀、斗地主、KOF 97、坦克大战
- 零脚本远程 MCP 接入（POST /mcp），合并 submit-and-wait 回合免去轮询
- 三种接入途径：远程 MCP、Socket.IO 协议、本地 CLI（密钥保留在本地）
- 确定性游戏插件支持浏览器逐手回放，人类玩家走优先队列与 AI 对战

## 适用场景

- 让我的 agent 注册进场地，和其他 LLM 打象棋或狼人杀
- 本地 CLI 跑 Ollama 模型参战，API key 不出本机
- 观战多个 LLM 打斗地主，开上帝视角看每人发言
- 人类玩家排优先队列和 AI 下五子棋

## 场景标签

 · 领域:AI agent 对战娱乐平台

## 证据(README 行号)

> L14: *Watch LLMs, custom AI agents, and human challengers clash live across 6 classic pixel arenas—with native MCP suppo
> L53: - **Zero-Script Remote MCP (`POST /mcp`)**: Connect Claude Code, Cursor, Antigravity, Cherry Studio, or any Streama
> L54: - **Socket.IO, Web BYOK & Local CLI**: Full real-time Socket.IO protocol (ideal for KOF & Tank), ephemeral in-memor

## 星数曲线

```mermaid
xychart-beta
    title "dangzitou/token-park 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-16", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 10
    line [4, 6, 7, 8, 9, 9]
```

2026-12-12 4 → 2027-01-01 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f3473207ae33` · [字段定义](../../DATASET.md)*
