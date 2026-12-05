# SikamikanikoBG/patzer

⭐ 87 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/SikamikanikoBG/patzer) · [官网](https://sikamikanikobg.github.io/patzer/) · 个人维护

**自托管国际象棋平台：复盘、对弈与本地 LLM 教练**

单容器自托管应用，复刻 Chess.com/Lichess 常用工作流：拉取 Chess.com/Lichess 公开对局或粘贴 PGN，用内置 Stockfish 生成逐手分类、准确率、估算 Elo、评估图与主变；支持对 Stockfish 七档对弈与同服务器 WebSocket 实时对战。AI Coach 需自行接入 Ollama/LM Studio/vLLM 主机（或托管 DeepSeek/Gemini API），LLM 仅基于服务端已算出的引擎事实作讲解，不自行分析。多用户家庭场景、7 种语言、Docker/Nix 部署。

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

- 内置 Stockfish 的对局复盘：逐手分类、准确率%、估算 Elo、评估图
- AI Coach 使用自托管 Ollama/LM Studio/vLLM，答案经引擎裁决校验后展示
- 多用户家庭模式：管理员控制台、kid-mode、每档案语言设置
- 单 Docker 容器运行，数据存 SQLite，支持 Pi/NAS 部署

## 适用场景

- 在家中服务器上自托管复盘我的 Chess.com/Lichess 对局
- 用本地小模型给孩子的下棋错误做讲解
- 和朋友在同一服务器上实时对战并保存棋谱
- 离线练习开局与 69 课互动教程

## 场景标签

 · 领域:游戏/自托管应用

## 证据(README 行号)

> L5:  Your private Chess.com. Self-hosted, AI-coached, family-friendly.
> L26: - **Bring your own LLM.** The AI coach runs against your own Ollama, LM Studio or vLLM host. The coach teaches, but
> L31: Patzer is a tiny, self-hosted take on the Chess.com / Lichess workflow you actually use:

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/patzer 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 45 --> 90
    line [57, 48, 66, 68, 69, 71, 73, 74, 77, 78, 79, 81, 80, 81, 82, 84, 86, 87, 87]
```

2026-11-02 57 → 2026-12-05 87（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6e1d09ce3573` · [字段定义](../../DATASET.md)*
