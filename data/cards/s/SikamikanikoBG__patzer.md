# SikamikanikoBG/patzer

⭐ 102 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SikamikanikoBG/patzer) · [官网](https://sikamikanikobg.github.io/patzer/) · 个人维护

**自托管国际象棋平台：复盘分析、对弈与本地 LLM 教练**

单 Docker 容器运行的自托管棋类应用，覆盖 Chess.com/Lichess 式工作流：导入公开棋局并以内置 Stockfish 生成逐步分类、准确率、估算 Elo 与引擎推荐线；内置对弈（Stockfish 七个等级、WebSocket 同服 PvP）、69 课教学与开局训练器、多用户家庭管理（kid-mode、多语言 UI）。AI Coach 不自行分析：服务器用 chess.js 与 Stockfish 计算事实后交给用户自接的 Ollama/LM Studio/vLLM 本地模型转述为教学，答案会先与引擎裁决比对。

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

- Game Review：Stockfish 逐步分类、准确率、Elo 估算、eval 曲线与引擎线
- AI Coach 用自带 Ollama/LM Studio/vLLM 主机，服务器算事实后由 LLM 讲解并防幻觉校验
- 对弈 Bot 七级 Stockfish 与同服 WebSocket PvP
- 69 课 Learn 教程与带每日复习的开局训练器，8 种语言 UI 与教练提示词

## 适用场景

- 在家庭 NAS/Pi 上搭建私有棋局复盘与教学平台
- 用本地小模型获得不编造着法的 AI 教练讲解
- 导入自己 Chess.com/Lichess 公开对局做引擎复盘

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L26: - **Bring your own LLM.** The AI coach runs against your own Ollama, LM Studio or vLLM host. The coach teaches, but
> L149:  Architecture: your browser talks HTTPS/WebSocket to one Docker container running a Hono server, native Stockfish 

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/patzer 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 76 --> 102
    line [78, 79, 81, 80, 81, 82, 84, 86, 87, 88, 91, 93, 94, 97, 98, 100]
```

2026-11-19 78 → 2026-12-18 100（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6ce3d3092bb8` · [字段定义](../../DATASET.md)*
