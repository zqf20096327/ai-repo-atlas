# SikamikanikoBG/patzer

⭐ 94 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/SikamikanikoBG/patzer) · [官网](https://sikamikanikobg.github.io/patzer/) · 个人维护

**自托管的国际象棋平台：复盘、对弈与本地 LLM 教练**

单 Docker 容器的自托管国际象棋应用，提供对 Chess.com/Lichess 对局的复盘（基于内置 Stockfish 的着法分级、准确率、Elo 估算、评估曲线）、与 Stockfish 七档对弈、同服 WebSocket 实时对弈、69 节交互课程与开局训练器。AI 教练接入用户自有的 Ollama/LM Studio/vLLM 主机，服务器先用 chess.js 与 Stockfish 计算事实再交由 LLM 解说，并对 LLM 回答做引擎校验。面向家庭多用户场景，含儿童模式、多语言 UI 与可选 OIDC 单点登录。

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

- AI 教练仅基于服务器端引擎事实解说，答案先经引擎校验再展示
- 支持自有 Ollama/LM Studio/vLLM 主机，可选 DeepSeek/Gemini/OpenRouter API
- 单容器自托管，支持树莓派/NAS/旧笔记本，无遥测
- 多用户家庭配置：管理控制台、儿童模式、7 语言 UI 与教练提示

## 适用场景

- 在自己家里托管一套家庭国际象棋平台，数据不出家门
- 用自己的本地 LLM 给棋局复盘配上教练讲解
- 导入 Chess.com/Lichess 公开对局做 Stockfish 分级复盘
- 给孩子用儿童模式学棋、做题与开局训练

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5:  Your private Chess.com. Self-hosted, AI-coached, family-friendly.
> L26: - **Bring your own LLM.** The AI coach runs against your own Ollama, LM Studio or vLLM host. The coach teaches, but
> L105: > **What works without any extras:** play vs Stockfish, play vs friend on the same server,

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/patzer 星数(近 17 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 71 --> 96
    line [73, 74, 77, 78, 79, 81, 80, 81, 82, 84, 86, 87, 88, 91, 93, 94, 94]
```

2026-11-15 73 → 2026-12-14 94（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `34fe2567d514` · [字段定义](../../DATASET.md)*
