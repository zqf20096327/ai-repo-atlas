# SikamikanikoBG/patzer

⭐ 111 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/SikamikanikoBG/patzer) · [官网](https://sikamikanikobg.github.io/patzer/) · 个人维护

**自托管国际象棋平台：复盘、对弈、教学与本地 LLM 教练**

单 Docker 容器的自托管国际象棋应用，复刻 Chess.com/Lichess 工作流：拉取 Chess.com/Lichess 对局或粘贴 PGN，用内置 Stockfish 做逐手分类（Brilliant 到 Blunder）、准确率、估计 Elo 与评估曲线；支持人机对弈（7 个 Stockfish 档位）、WebSocket 实时对战、69 节互动课程与开局训练器。AI 教练接入用户自备的 Ollama/LM Studio/vLLM 主机（或 DeepSeek/Gemini/OpenRouter），LLM 只解释服务器侧由 chess.js 与 Stockfish 计算出的事实，答案显示前会对照引擎判定校验。多用户家庭化设计，含 kid-mode，9 种语言。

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

- AI 教练只基于服务器侧引擎事实讲解，显示前对照 Stockfish 判定校验
- 接入自备 Ollama/LM Studio/vLLM 主机，向导校验 URL 并列出可用模型
- 单容器部署，可运行于 Pi/NAS/旧笔记本，无云、无遥测
- 逐手分类、准确率、估计 Elo、评估曲线与主线引擎变化

## 适用场景

- 在家里服务器上管理家人多账户的对弈与复盘
- 用自己的本地模型给棋局错误做教练式讲解
- 导入 Chess.com/Lichess 公开对局做复盘分析
- 给孩子开 kid-mode 并用简化课程学棋

## 场景标签

 · 领域:游戏/自托管应用

## 证据(README 行号)

> L5:  Your private Chess.com. Self-hosted, AI-coached, family-friendly.
> L26: - **Bring your own LLM.** The AI coach runs against your own Ollama, LM Studio or vLLM host. The coach teaches, but
> L105: > **What works without any extras:** play vs Stockfish, play vs friend on the same server,

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/patzer 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 78 --> 114
    line [81, 82, 84, 86, 87, 88, 91, 93, 94, 97, 98, 100, 102, 103, 105, 109, 110, 111]
```

2026-11-25 81 → 2026-12-24 111（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1db3d1ec0b38` · [字段定义](../../DATASET.md)*
