# SikamikanikoBG/patzer

⭐ 122 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/SikamikanikoBG/patzer) · [官网](https://sikamikanikobg.github.io/patzer/) · 个人维护

**自托管国际象棋平台：复盘、对弈、教学与本地 LLM 教练**

单 Docker 容器的自托管国际象棋应用，提供对 Chess.com/Lichess 公开棋局的引擎复盘（基于内置 Stockfish 的着法分类、准确率、Elo 估计、评估曲线）、15 个风格化 bot 对弈、同服务器 WebSocket PvP、4000 道 Lichess 谜题、71 课教学与开局训练器。AI 教练需用户自备 Ollama/LM Studio/vLLM 主机（或 DeepSeek/Gemini/OpenRouter 密钥），仅解释着法而事实判定由服务端引擎完成，答案与引擎矛盾会被拦截。多用户、儿童模式、9 种语言。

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

- 内置 Stockfish 复盘：9 级着法分类、准确率、Elo 估计与评估曲线
- AI 教练接入自备 Ollama/LM Studio/vLLM 主机，仅本地/内网地址，教练不得与引擎结论矛盾
- 15 个带等级与风格的 bot、4000 道 Lichess 谜题、71 课互动教学与开局训练
- 多用户管理台、儿童模式与 OpenID Connect 单点登录

## 适用场景

- 在家用 NAS 或旧笔记本自建家庭国际象棋平台
- 导入 Chess.com/Lichess 棋局做引擎复盘
- 用本地 LLM 给孩子当象棋教练并启用儿童模式
- 在开局训练器和谜题中复习自己的错着

## 场景标签

 · 领域:游戏/自托管服务

## 证据(README 行号)

> L5:  Your private Chess.com. Self-hosted, AI-coached, family-friendly.
> L39: - **AI Coach (your LLM)** — point at any Ollama, LM Studio or vLLM host (or, if you have no GPU to spare, the hoste
> L173:  Architecture: your browser talks HTTPS/WebSocket to one Docker container running a Hono server, native Stockfish 

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/patzer 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 81 --> 125
    line [84, 86, 87, 88, 91, 93, 94, 97, 98, 100, 102, 103, 105, 109, 110, 111, 117, 120, 122]
```

2026-11-28 84 → 2026-12-27 122（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `cba7af20278c` · [字段定义](../../DATASET.md)*
