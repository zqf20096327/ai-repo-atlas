# SikamikanikoBG/patzer

⭐ 87 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/SikamikanikoBG/patzer) · [官网](https://sikamikanikobg.github.io/patzer/) · 个人维护

**自托管国际象棋平台：棋局复盘、对弈与本地 LLM 教练**

单 Docker 容器的自托管国际象棋应用，复刻 Chess.com/Lichess 工作流：拉取公开棋局或粘贴 PGN 后用内置 Stockfish 逐步分类走法并给出准确率、估算 Elo、评测图与引擎推荐线；支持与 Stockfish 七档对弈、同服务器 WebSocket 实时 PvP、69 课交互教学与开局训练。AI 教练接用户自备的 Ollama/LM Studio/vLLM 主机，服务器先用 chess.js 与 Stockfish 计算事实再交由 LLM 讲解，并在展示前用引擎裁决校验 LLM 回答。多用户、家庭模式、七种界面语言。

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

- 内置 Stockfish 棋局复盘：走法九级分类、准确率、估算 Elo、评测图与引擎线
- AI 教练接入自备 Ollama/LM Studio/vLLM，服务器先算事实再交 LLM 讲解并做引擎裁决校验
- 与 Stockfish 七档对弈、同服务器 WebSocket PvP、教学与开局训练
- 多用户管理台、儿童模式、OpenID Connect 单点登录（可选）

## 适用场景

- 把 Chess.com/Lichess 对局导入本地做逐步复盘分析
- 家庭局域网内多人对弈并管理成员档案
- 用本地小模型获得基于引擎事实的走法讲解
- 训练开局库并按日复习走法

## 场景标签

 · 领域:游戏/自托管服务

## 证据(README 行号)

> L26: - **Bring your own LLM.** The AI coach runs against your own Ollama, LM Studio or vLLM host. The coach teaches, but
> L37: - **AI Coach (your LLM)** — point at any Ollama, LM Studio or vLLM host (or, if you have no GPU to spare, the hoste
> L140:  Architecture: your browser talks HTTPS/WebSocket to one Docker container running a Hono server, native Stockfish 

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/patzer 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 45 --> 90
    line [48, 66, 68, 69, 71, 73, 74, 77, 78, 79, 81, 80, 81, 82, 84, 86, 87, 87]
```

2026-11-07 48 → 2026-12-07 87（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `313d8982a8f7` · [字段定义](../../DATASET.md)*
