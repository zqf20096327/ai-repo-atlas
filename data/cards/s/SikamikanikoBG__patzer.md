# SikamikanikoBG/patzer

⭐ 134 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/SikamikanikoBG/patzer) · [官网](https://sikamikanikobg.github.io/patzer/) · 个人维护

**自托管的 Chess.com 替代品：棋局复盘与本地 LLM 教练**

Patzer 是一个单 Docker 容器的自托管国际象棋平台：从 Chess.com/Lichess 导入公开对局或粘贴 PGN，用内置 Stockfish 做逐步走子分类、准确率、估算 Elo 与评估曲线；提供 15 个风格化 bot 对弈、同服务器 WebSocket PvP、4,000 道 Lichess 谜题、71 节交互课程与开局训练器。AI Coach 将 LLM（Ollama/LM Studio/vLLM 自建主机，或 DeepSeek、Gemini、OpenRouter API）接入讲解，事实分析由 Stockfish 服务端完成以约束模型输出。支持多用户、儿童模式、9 种语言与 SSO。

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

- 内置 Stockfish 的走子分类复盘：Brilliant→Blunder 九级、准确率、估算 Elo、评估曲线
- AI Coach 绑定自建 Ollama/LM Studio/vLLM 主机，引擎事实服务端计算以限制幻觉
- 15 个带评分与风格的 bot、同服务器实时 PvP、4,000 道 Lichess 谜题、71 节课程
- 多用户与儿童模式、九种语言界面与教练提示词、可选 OIDC 单点登录

## 适用场景

- 把我在 Chess.com/Lichess 的公开对局导入本地做逐步复盘
- 在家里的 Pi/NAS 上给全家搭一个无广告、可锁儿童模式的下棋站
- 用本地小模型让 AI 教练讲解我为什么走错，而不用把棋谱传上云

## 场景标签

 · 领域:游戏/自托管应用

## 证据(README 行号)

> L5:  Your private Chess.com. Self-hosted, AI-coached, family-friendly.
> L6:  Stockfish + your own LLM (Ollama, LM Studio or vLLM), in one Docker container.
> L33: Patzer is a tiny, self-hosted take on the Chess.com / Lichess workflow you actually use:

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/patzer 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 83 --> 136
    line [87, 88, 91, 93, 94, 97, 98, 100, 102, 103, 105, 109, 110, 111, 117, 120, 122, 125, 128, 130, 132, 132]
```

2026-12-04 87 → 2027-01-02 132（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `9913f618c83d` · [字段定义](../../DATASET.md)*
