# SikamikanikoBG/patzer

⭐ 125 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/SikamikanikoBG/patzer) · [官网](https://sikamikanikobg.github.io/patzer/) · 个人维护

**自托管的家庭国际象棋平台：复盘、对战、教学与本地 LLM 教练**

单 Docker 容器部署的国际象棋自托管应用：从 Chess.com/Lichess 拉取或粘贴 PGN 复盘，内置 Stockfish 输出着法分级、准确率、估算 Elo 与关键局面；支持 15 个风格化 bot 对战、同服务器 WebSocket PvP、71 课教学、开局训练与 4000 道谜题。AI 教练接入用户自有的 Ollama/LM Studio/vLLM 主机，只解释不分析，事实由引擎服务端算出；无 GPU 可选 DeepSeek、Gemini、OpenRouter API。面向家庭多用户，含儿童模式与 9 种语言。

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

- 内置 Stockfish 的 Game Review：着法分级、准确率、eval 曲线、关键局面
- AI 教练自带 Ollama/LM Studio/vLLM 主机，教练解释与引擎事实分离防幻觉
- 15 个带等级与风格的 bot、WebSocket PvP、71 课教学与 4000 谜题
- 多用户管理台、儿童模式、9 种语言、单容器部署

## 适用场景

- 在家庭服务器上复盘我在 Chess.com/Lichess 的对局
- 让孩子用儿童模式与专用棋子名称学棋
- 接入本地 Ollama 模型获得走法讲解教练
- 赛前用 Scout 查看对手的习惯与弱点

## 场景标签

 · 领域:游戏/体育分析

## 证据(README 行号)

> L27: - **Bring your own LLM.** The AI coach runs against your own Ollama, LM Studio or vLLM host. The coach teaches, but
> L40: - **AI Coach (your LLM)** — point at any Ollama, LM Studio or vLLM host (or, if you have no GPU to spare, the hoste
> L5:  Your private Chess.com. Self-hosted, AI-coached, family-friendly.

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/patzer 星数(近 20 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 83 --> 128
    line [86, 87, 88, 91, 93, 94, 97, 98, 100, 102, 103, 105, 109, 110, 111, 117, 120, 122, 125, 125]
```

2026-11-30 86 → 2026-12-29 125（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `ff42f5bdb543` · [字段定义](../../DATASET.md)*
