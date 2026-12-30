# Chess-analysis-mcp/tintins-chess-analysis

⭐ 72 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Chess-analysis-mcp/tintins-chess-analysis) · [官网](https://chess-analysis-mcp.github.io/tintins-chess-analysis/) · 个人维护

**本地国际象棋复盘工具：引擎逐手讲解+可选 AI 教练**

桌面应用（Mac zip 安装包，Windows/Linux 启动脚本），首次打开自动下载 Stockfish。对整局棋逐手生成自然语言点评，无需 AI 或联网；提供双方准确率报告、胜负曲线、互动棋盘与错题画像，并自动同步 Lichess/Chess.com 新对局。可选接入 AI 教练 Snowie：经 Claude Code/Codex CLI、Ollama/LM Studio 或 API key 回答走法问题；同一分析也可作为 MCP server 在 Claude Code 内调用。数据保留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stockfish 逐手自然语言讲解，无需 AI 或联网
- 支持 Lichess/Chess.com 账号同步与 PGN 导入
- AI 教练可接 Claude/ChatGPT 套餐、Ollama/LM Studio 或 API key
- 同套分析可作为 MCP server 在 Claude Code 中使用

## 适用场景

- 复盘自己 Lichess/Chess.com 的近期对局，找出反复出现的错误
- 粘贴 PGN 让引擎逐手解释走法
- 在 Claude Code 里直接下指令分析一局棋
- 在 Lichess 题库上做带讲解的战术训练

## 场景标签

 · 领域:游戏/棋类分析工具

## 证据(README 行号)

> L7: Stockfish reviews your whole chess game, and every move gets a note in plain words. Want to know more?
> L47: - **Every move explained in words**, with no AI or internet needed

## 星数曲线

```mermaid
xychart-beta
    title "Chess-analysis-mcp/tintins-chess-analysis 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 59 --> 73
    line [60, 61, 63, 64, 65, 66, 68, 69, 72, 72]
```

2026-12-01 60 → 2026-12-30 72（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4021efc83c04` · [字段定义](../../DATASET.md)*
