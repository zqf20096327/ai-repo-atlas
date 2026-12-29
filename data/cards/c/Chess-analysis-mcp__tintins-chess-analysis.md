# Chess-analysis-mcp/tintins-chess-analysis

⭐ 72 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Chess-analysis-mcp/tintins-chess-analysis) · [官网](https://chess-analysis-mcp.github.io/tintins-chess-analysis/) · 个人维护

**面向棋手：用 Stockfish+LLM 以通俗语言复盘讲解对局错误**

以 MCP 服务器与交互式网页棋盘两种形态运行的国际象棋复盘工具：本地 Stockfish 引擎完成整局审查，按 win%-drop 阈值列出错误、生成准确率报告与胜率曲线，并提供多 PV 箭头、威胁提示与自由探索棋盘。可选 AI 教练以引擎事实为上下文回答提问、讲解战术主题，默认经 Claude Code 接入，也可换用其他模型。可从 Lichess/Chess.com 按用户名拉取对局或粘贴 PGN。附带带 Glicko-2 评分的战术题训练器，并能把个人过往失误转成练习题。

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

- Stockfish 引擎审查 + 本地走法解释，AI 教练基于引擎事实作答以减少臆测
- MCP 服务器与网页棋盘共享同一引擎进程，分析结果一致
- 可从 Lichess/Chess.com 按用户名同步对局，支持任意 PGN
- 战术题训练器：Glicko-2 评分、Storm 限时、个人失误转题

## 适用场景

- 复盘自己在 Lichess/Chess.com 或 PGN 对局中的失误
- 在 Claude Code 终端里用自然语言询问某步棋为何是错误
- 做战术题训练并由 AI 讲解每题背后的战术模式
- 查看一段时间内的对局统计与常见失误主题

## 场景标签

 · 领域:游戏/棋类分析工具

## 证据(README 行号)

> L9: real **Stockfish** lines instead of guessed. Under the hood it reviews your game with the engine and
> L26: > **AI coaching is optional.** The board, move notes, reports and personal puzzles work
> L67: One Python process holds one Stockfish engine pool and one in-memory review session. The MCP server

## 星数曲线

```mermaid
xychart-beta
    title "Chess-analysis-mcp/tintins-chess-analysis 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 59 --> 73
    line [60, 61, 63, 64, 65, 66, 68, 69, 72, 72]
```

2026-11-30 60 → 2026-12-29 72（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `0b698bb494da` · [字段定义](../../DATASET.md)*
