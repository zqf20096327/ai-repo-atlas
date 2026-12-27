# Chess-analysis-mcp/tintins-chess-analysis

⭐ 69 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Chess-analysis-mcp/tintins-chess-analysis) · [官网](https://chess-analysis-mcp.github.io/tintins-chess-analysis/) · 个人维护

**面向棋手的 Stockfish+LLM 复盘教练：MCP 服务与网页棋盘**

一个国际象棋复盘工具，提供两种运行形态：作为 MCP 服务器接入 Claude Code 终端，以及一个交互式网页棋盘，两者共享同一引擎进程与分析会话。核心机制：本地 Stockfish 引擎池做整局复盘，按 Lichess 式胜率跌幅标注失误，输出失误清单、胜率曲线、多 PV 最佳着法箭头与互动棋盘；可选的 AI 教练在提供引擎事实的前提下用自然语言解释局面。支持 Lichess/Chess.com 按用户名同步棋局与任意 PGN 导入，附带 Glicko-2 评分的战术谜题训练，可将本人过往失误转为练习题。棋盘部分离线可用，AI 教练默认走 Claude Code，也可换其他模型。安装上提供 macOS 应用包与 Windows/Linux 双击启动器，自动经 uv 安装 Python 与 Stockfish。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器与网页棋盘共享同一 Stockfish 引擎池与分析会话
- 整局复盘输出失误分级、胜率图、多 PV 最佳着法与威胁提示
- AI 教练可选：默认经 Claude Code，可换 ChatGPT via Codex 或自接模型
- 内置 Glicko-2 评分谜题训练与个人失误转化练习

## 适用场景

- 把棋局导入后逐个分析自己的失误与更佳着法
- 在 Claude Code 里用对话方式分析 PGN 棋局
- 绑定 Lichess/Chess.com 账号自动同步并后台复盘新棋局
- 训练战术谜题并让 AI 解释每个解法背后的模式

## 场景标签

 · 领域:游戏/棋类分析工具

## 证据(README 行号)

> L26: > **AI coaching is optional.** The board, move notes, reports and personal puzzles work
> L67: One Python process holds one Stockfish engine pool and one in-memory review session. The MCP server
> L73: Stockfish and the rule-based notes run locally. Chat and AI summaries use the selected provider.

## 星数曲线

```mermaid
xychart-beta
    title "Chess-analysis-mcp/tintins-chess-analysis 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-27"]
    y-axis "stars" 59 --> 70
    line [60, 61, 63, 64, 65, 66, 68, 69, 69]
```

2026-11-28 60 → 2026-12-27 69（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `9e789c4fa157` · [字段定义](../../DATASET.md)*
