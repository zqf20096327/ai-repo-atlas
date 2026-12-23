# SikamikanikoBG/patzer

⭐ 110 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/SikamikanikoBG/patzer) · [官网](https://sikamikanikobg.github.io/patzer/) · 个人维护

**自托管国际象棋平台：复盘、对弈、课程与本地 LLM 教练**

单 Docker 容器运行的自托管国际象棋应用，覆盖 Chess.com/Lichess 式工作流：复盘（导入公开棋局或粘贴 PGN，用内置 Stockfish 分类着法、算准确率与 Elo）、七档 Bot 对弈、同服 WebSocket 实时对战、69 节交互式课程与开局训练器。AI 教练接入用户自有的 Ollama/LM Studio/vLLM 主机（或可选托管 API），事实由服务端 Stockfish 与 chess.js 计算，LLM 仅作解说并在展示前与引擎结论核对，小本地模型即可使用。家庭多用户、九种语言、家长模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 教练接入自有 Ollama/LM Studio/vLLM 主机，事实由服务端引擎计算、答案经引擎核对
- 单 Docker 容器自托管，支持树莓派/NAS/旧笔记本，无遥测
- 复盘功能：着法分类、准确率、Elo 估算、评估曲线、引擎主变
- 69 节交互式课程与开局训练器，多用户与儿童模式

## 适用场景

- 在家中服务器上搭建自己的 Chess.com/Lichess 复盘与对弈平台
- 用本地小模型获得不编造着法的开局与失误讲解
- 家庭多成员共用一个棋类服务器，儿童档案启用防误着警告
- 导入 Chess.com/Lichess 公开棋局进行 Stockfish 复盘

## 场景标签

 · 领域:游戏/自托管服务

## 证据(README 行号)

> L5:  Your private Chess.com. Self-hosted, AI-coached, family-friendly.
> L26: - **Bring your own LLM.** The AI coach runs against your own Ollama, LM Studio or vLLM host. The coach teaches, but
> L31: Patzer is a tiny, self-hosted take on the Chess.com / Lichess workflow you actually use:

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/patzer 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 77 --> 113
    line [80, 81, 82, 84, 86, 87, 88, 91, 93, 94, 97, 98, 100, 102, 103, 105, 109, 110]
```

2026-11-24 80 → 2026-12-23 110（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f22e1176e1d1` · [字段定义](../../DATASET.md)*
