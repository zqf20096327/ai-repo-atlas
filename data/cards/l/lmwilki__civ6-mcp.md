# lmwilki/civ6-mcp

⭐ 273 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/lmwilki/civ6-mcp) · [官网](https://civ6-mcp.lwilko.com) · 个人维护

**让 LLM agent 通过 MCP 玩《文明 VI》的服务器**

一个 MCP 服务器，通过《文明 VI》自带的 FireTuner 调试接口建立 TCP 连接，生成并执行 Lua 代码读写游戏状态，向 LLM 返回文本化的局面叙述。提供 76 个工具覆盖单位移动、城市管理、外交、贸易、宗教、科技、胜利条件等完整回合流程，并带 end_turn 前后快照报告。可用于驱动 agent 完整对局，也可作为多回合战略推理评测基准。需要已购游戏、Python 3.12+ 与 MCP 客户端，开启 Tuner 会禁用成就。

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

- 76 个 MCP 工具覆盖单位/城市/外交/贸易/宗教等玩法循环
- 通过游戏自带规则接口（FireTuner+Lua VM）操作，非作弊路径
- end_turn 生成回合快照报告（受损、增长、生产、威胁）
- 附 evals/civbench.py 基准测试 harness 与 AGENTS.md agent 指南

## 适用场景

- 让 Claude Code/Codex 等 MCP 客户端代理操控《文明 VI》对局
- 以 300+ 回合完整对局评测 LLM 的多回合战略推理
- 旁观 agent 打游戏并回放会话

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: An MCP server that lets LLM agents play full games of Civilization VI.
> L5: Connect any MCP-compatible client — Claude Code, Codex, Gemini CLI, or your own — to a running Civ 6 game. The agent
> L9: 76 tools covering the full gameplay loop:

## 星数曲线

```mermaid
xychart-beta
    title "lmwilki/civ6-mcp 星数(近 18 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 250 --> 275
    line [252, 253, 256, 257, 259, 260, 261, 262, 263, 264, 265, 266, 267, 269, 270, 272, 273, 273]
```

2026-11-30 252 → 2026-12-29 273（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ebe4334b3bf0` · [字段定义](../../DATASET.md)*
