# arkhamiteuz/chess-review

⭐ 3 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/arkhamiteuz/chess-review) · [官网](https://arkhamiteuz.github.io/chess-review/) · 个人维护

**本地免费的国际象棋对局复盘工具：结合引擎最优解与人类可发现性**

本地运行的国际棋局复盘工具：Stockfish 给出最优着法评估，Maia-3 模型输出 800/1200/1600/2000 等级人类棋手走出该着法的概率（findability）。功能包括着法分类（blunder 至 brilliant）、准确率、转折点图表与 motif 标签，支持从 chess.com 用户名、对局 URL 或 PGN 导入；可选接入 Gemini 与 LLM 脚本生成教练笔记。输出 HTML+JSON 报告，附本地 Web UI。需自行准备 Stockfish 二进制与 Maia ONNX 权重，README 声明本地配置非一键完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stockfish 评估叠加 Maia-3 人类可发现性阶梯（800-2000 分档）
- 支持 chess.com 用户名/URL/PGN/Lichess 多种导入方式，无每日次数限制
- 着法分类基于 Lichess win% 公式，输出准确率与转折点图
- 可选 Gemini motif 标签与 LLM 教练笔记，通过用户自备脚本接入

## 适用场景

- 免费无限制地复盘自己的 chess.com 对局
- 查看某个失误棋着在自身等级段是否本可发现
- 分析 bot 对局或任意 PGN 文件

## 场景标签

 · 领域:游戏/棋类分析工具

## 证据(README 行号)

> L5: Stockfish tells you the best move. It doesn't tell you whether a human at
> L36:  at 800 / 1200 / 1600 / 2000 finds the best move (Maia-3 5M, ONNX).

## 星数曲线

```mermaid
xychart-beta
    title "arkhamiteuz/chess-review 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d24da1db6622` · [字段定义](../../DATASET.md)*
