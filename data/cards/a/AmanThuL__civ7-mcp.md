# AmanThuL/civ7-mcp

⭐ 4 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/AmanThuL/civ7-mcp) · 个人维护

**把 AI 助手接入《文明7》的 MCP 服务器，用于教练指导与自动代打**

一个面向 Sid Meier's Civilization VII 1.5.x 的 MCP 服务器，通过 CDP（9444 端口）或 FireTuner TCP（4318 端口）将 Claude Code、Codex、Cursor、Gemini CLI 等 AI 客户端接入运行中的对局。默认注册 43 个工具（23 只读 + 20 操作），支持只读教练模式（CIV7_MCP_READ_ONLY）、回合结束后的状态 diff 与 JSONL 日记、战争迷雾强制过滤，以及对删单位、宣战等高风险操作的 confirm 确认护栏。需 Node.js >= 22，实测于 macOS 1.5.1，FireTuner 回退路径未实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 只读 + 20 操作共 43 个 MCP 工具，可切只读模式
- 经 CDP WebSocket 或 FireTuner TCP 桥接到 Civ 7，自动回退
- 战争迷雾强制过滤与高风险操作的 confirm 护栏
- 回合 diff 与 JSONL 结构化对局日记

## 适用场景

- 让 AI 客户端只读分析对局并给出建议
- AI 自动执行回合操作代打整局
- 查阅回合阻塞、空闲队列、威胁等对局概览

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: An **MCP server for Sid Meier's Civilization VII** (`1.5.x`) that bridges AI assistants (Claude Code, Codex, Cursor,
> L121: 1. **`src/transport/`** — Serialized CDP WebSocket client (`9444`) and binary FireTuner TCP client (`4318`) with a
> L124: 4. **`src/mcp/`** — `McpServer` tool registration, Zod schemas, atomic JSONL turn diary, and stdio transport (all 

## 星数曲线

```mermaid
xychart-beta
    title "AmanThuL/civ7-mcp 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `361799459bea` · [字段定义](../../DATASET.md)*
