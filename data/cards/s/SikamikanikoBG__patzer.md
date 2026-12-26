# SikamikanikoBG/patzer

⭐ 120 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/SikamikanikoBG/patzer) · [官网](https://sikamikanikobg.github.io/patzer/) · 个人维护

**自托管国际象棋平台：复盘、对弈、教学，AI 教练接入本地 LLM**

单 Docker 容器的自托管国际象棋应用，复刻 Chess.com/Lichess 工作流：拉取 Chess.com/Lichess 对局或粘贴 PGN，用内置 Stockfish 做逐步分类（Brilliant→Blunder）、准确率、估算 Elo 与评估曲线；支持对 Stockfish 七档对弈、同服务器 WebSocket 实时 PvP、69 课互动教学与开局训练器。AI 教练为可选功能：服务器端先用 chess.js 与 Stockfish 算出事实，再交给用户自备的 Ollama/LM Studio/vLLM 主机转述，且每个回答先对照引擎结论校验。多用户、多语言、无遥测。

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

- 内置 Stockfish 的对局复盘：逐步分类、准确率、估算 Elo、引擎推荐线
- AI 教练由服务器先算事实再交 LLM 转述，答案须过引擎校验以防幻觉
- 对 Bot 七档对弈、同服实时 PvP、69 课教学与开局复习队列
- 单容器部署于 Pi/NAS/旧笔记本，无云端依赖与遥测

## 适用场景

- 在家里服务器上复盘我在 Chess.com/Lichess 的公开对局
- 不用账号也能给孩子一个带 kid-mode 的家庭对弈平台
- 接入我自己的 Ollama 让本地小模型解释每步棋的成败原因

## 场景标签

 · 领域:游戏/自托管平台

## 证据(README 行号)

> L5:  Your private Chess.com. Self-hosted, AI-coached, family-friendly.
> L37: - **AI Coach (your LLM)** — point at any Ollama, LM Studio or vLLM host (or, if you have no GPU to spare, the hoste

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/patzer 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 79 --> 123
    line [82, 84, 86, 87, 88, 91, 93, 94, 97, 98, 100, 102, 103, 105, 109, 110, 111, 117, 120]
```

2026-11-27 82 → 2026-12-26 120（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d67d24e4ed5e` · [字段定义](../../DATASET.md)*
