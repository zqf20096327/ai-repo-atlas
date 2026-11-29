# SikamikanikoBG/patzer

⭐ 84 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/SikamikanikoBG/patzer) · [官网](https://sikamikanikobg.github.io/patzer/) · 个人维护

**自托管国际象棋平台：复盘、对弈与本地 LLM 教练**

单 Docker 容器的自托管象棋平台，覆盖 Chess.com/Lichess 式工作流：拉取公开棋局或粘贴 PGN 后用内置 Stockfish 做逐手分类、准确率、估算 Elo 与引擎线路；支持对 Stockfish 七档对弈、同服务器 WebSocket 实时 PvP、69 课教学与开局训练。AI Coach 接用户自己的 Ollama/LM Studio/vLLM 主机，服务器端用 chess.js 与 Stockfish 预先算好事实供 LLM 解释，并对照引擎结论过滤答案；无 LLM 时 Coach 面板仅显示引擎事实。多用户家庭向，含管理员控制台、儿童模式与多语言。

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

- 内置 Stockfish 的逐手复盘分类、准确率与估算 Elo
- AI Coach 接用户自备的 Ollama/LM Studio/vLLM 主机，服务器端先算事实再交 LLM 解释
- 单 Docker 容器部署，无云端依赖，数据留本地
- 多用户家庭配置：管理员控制台、儿童模式、7 语言 UI 与教练提示词

## 适用场景

- 在家庭服务器上自托管象棋学习与对弈平台
- 复盘自己在 Chess.com/Lichess 的公开棋局
- 用本地小模型获得基于引擎事实的走法讲解
- 给孩子配置儿童模式的学棋环境

## 场景标签

 · 领域:游戏/自托管应用

## 证据(README 行号)

> L5:  Your private Chess.com. Self-hosted, AI-coached, family-friendly.
> L26: - **Bring your own LLM.** The AI coach runs against your own Ollama, LM Studio or vLLM host. The coach teaches, but
> L109: > **What needs an LLM:** the AI Coach commentary voice. Until you point Patzer at an Ollama, LM Studio or

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/patzer 星数(近 22 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 45 --> 87
    line [52, 53, 54, 55, 56, 57, 48, 66, 68, 69, 71, 73, 74, 77, 78, 79, 81, 80, 81, 82, 84, 84]
```

2026-10-27 52 → 2026-11-29 84（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ee75b31f8cf9` · [字段定义](../../DATASET.md)*
