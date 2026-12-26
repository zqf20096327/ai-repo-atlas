# Chess-analysis-mcp/tintins-chess-analysis

⭐ 69 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Chess-analysis-mcp/tintins-chess-analysis) · [官网](https://chess-analysis-mcp.github.io/tintins-chess-analysis/) · 个人维护

**国际象棋复盘教练：Stockfish 引擎分析 + LLM 白话讲解**

以 Stockfish 引擎池为核心的复盘工具：扫描整局找出失误（按 win% 下降阈值分级），再用 LLM 生成基于引擎行棋依据的白话解释。MCP 服务器接入 Claude Code 终端使用，FastAPI 网页棋盘与终端共享同一引擎与会话；AI 教练聊天通过 headless claude CLI 使用 Claude 订阅，也可指向本地模型或 OpenAI 兼容供应商。支持 Lichess/Chess.com 按用户名取局与 PGN 粘贴，附带 Glicko-2 评分的战术题训练与错题转题。引擎分析部分无需任何模型即可工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引擎全盘复盘：失误分级清单、准确率、eval 条与 win graph
- LLM 白话解释基于预计算的引擎事实，非模型猜测
- 双入口共享分析：Claude Code MCP 服务器与网页棋盘同一进程
- Glicko-2 战术题训练，可将自己过往失误转成练习题

## 适用场景

- 复盘自己在 Lichess/Chess.com 的对局并理解每步失误原因
- 在 Claude Code 中用自然语言请求分析棋局
- 按弱点过滤战术题做针对性训练

## 场景标签

 · 领域:游戏/棋类训练工具

## 证据(README 行号)

> L9: real **Stockfish** lines instead of guessed. Under the hood it reviews your game with the engine and
> L26: > **Requires a Claude subscription** *(or a local model)***.** The AI-coach explanations and chat
> L75: One Python process holds one Stockfish engine pool and one in-memory review session. The MCP server

## 星数曲线

```mermaid
xychart-beta
    title "Chess-analysis-mcp/tintins-chess-analysis 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 59 --> 70
    line [60, 61, 63, 64, 65, 66, 68, 69, 69]
```

2026-11-27 60 → 2026-12-26 69（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `881391dcd585` · [字段定义](../../DATASET.md)*
