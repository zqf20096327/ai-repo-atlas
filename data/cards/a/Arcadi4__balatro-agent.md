# Arcadi4/balatro-agent

⭐ 35 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Arcadi4/balatro-agent) · [官网](https://www.nexusmods.com/balatro/mods/927) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 玩 Balatro 的 mod 与服务器**

由一个 Balatro mod（基于 SMODS/Lovely）加 MCP 服务器组成：将任意 MCP 兼容 AI 客户端接入正在运行的 Balatro 游戏，agent 可读取实时对局状态、选择盲注、出牌弃牌、购买小丑牌等，覆盖人类玩家的全部操作。通过文本工具调用工作，无需屏幕截图或视觉模型。提供 npx 启动的 MCP 服务器、Streamable HTTP 模式与 CLI，附带牌局手册与 Balatro Wiki 实时查询。需要 Steam 版游戏及 Node.js 20+。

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

- MCP 服务器以文本工具调用驱动游戏，无需视觉模型
- 覆盖选盲注、出牌、商店购买、重开对局等全部玩家操作
- 支持 stdio 与 Streamable HTTP 两种传输，--allow-origin 控制跨域
- 提供 play handbook、参考数据与 Balatro Wiki 实时查询

## 适用场景

- 让 Claude Code / Cursor 等 MCP 客户端代打 Balatro 对局
- 本地网页或 ChatGPT 页面在服务器运行时读取对局分析
- 用 code-mode 客户端在单个程序内链式调用游戏操作

## 场景标签

 · 领域:游戏/游戏工具

## 证据(README 行号)

> L7: Let an AI agent play Balatro. Balatro Agent connects any MCP-compatible AI client to a running game. The agent can r
> L46: ### 3. Connect your Agent

## 星数曲线

```mermaid
xychart-beta
    title "Arcadi4/balatro-agent 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24 --> 36
    line [25, 28, 29, 30, 32, 33, 34, 35, 35]
```

2026-12-04 25 → 2027-01-02 35（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b5d18f6c5fbb` · [字段定义](../../DATASET.md)*
