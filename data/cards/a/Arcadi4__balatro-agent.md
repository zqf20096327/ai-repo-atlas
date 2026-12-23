# Arcadi4/balatro-agent

⭐ 32 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Arcadi4/balatro-agent) · [官网](https://www.nexusmods.com/balatro/mods/927) · 个人维护

**让 AI agent 通过 MCP 玩 Balatro 的模组服务器**

由 Balatro 模组与 MCP 服务器组成：mod 装入游戏（基于 Lovely Injector 与 Steamodded），MCP 服务器将游戏状态暴露给任意 MCP 兼容客户端，agent 通过文本工具调用读取实时状态、选择盲注、出牌弃牌、购买小丑牌等，无需屏幕捕捉或视觉模型。支持 Claude Code、Cursor 等客户端，并提供面向代码型客户端的 --no-auto-context 模式。游戏状态与 Balatro Wiki 以 MCP resources 形式提供。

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

- 任意 MCP 兼容客户端可连接运行中的游戏，无需屏幕捕捉或视觉模型
- 覆盖选盲注、出弃牌、商店购买、用牌卖牌、开局续局重开等玩家全部操作
- 附带玩法手册、参考数据与 Balatro Wiki 实时查询
- 面向代码型客户端提供 --no-auto-context 模式减少冗余读取

## 适用场景

- 让 AI agent 用任意牌组自动打一局 Balatro
- 在 Claude Code/Cursor 中以自然语言指挥 agent 玩游戏
- 开发 MCP 游戏工具集时参考其资源与工具设计

## 场景标签

 · 领域:游戏/AI 工具

## 证据(README 行号)

> L7: Let an AI agent play Balatro. Balatro Agent connects any MCP-compatible AI client to a running game. The agent can r
> L48: Add the server to your MCP client configuration (Claude Code, Cursor, etc.), check the corresponding tutorials/docs

## 星数曲线

```mermaid
xychart-beta
    title "Arcadi4/balatro-agent 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 21 --> 33
    line [22, 24, 25, 28, 29, 30, 32]
```

2026-11-24 22 → 2026-12-23 32（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1c4229d25393` · [字段定义](../../DATASET.md)*
