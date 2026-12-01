# alem-world/alem-env

⭐ 58 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/alem-world/alem-env) · [官网](https://alem-world.github.io) · 组织维护 · 中文 README

**面向 LLM 与 MARL 的多智能体协调 JAX 基准环境**

Alem 是基于 JAX 的开放式多智能体协调基准，构建于 Craftax 之上，在长时程生存世界（探索、合成、交易、战斗）中引入程序化生成的协调任务、软分工、通信与可调协调难度。同一世界通过符号、像素与文本三种接口暴露，可被 MARL 智能体、语言智能体与人类使用。附 MARL 训练基线（IPPO/MAPPO 等）与 LLM 评测 harness（衍生自 BALROG），提供开放排行榜与人类游玩界面。NeurIPS 2026 Evaluations and Datasets Track 接收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一世界的符号/像素/文本三种接口，支持 MARL、语言智能体与人类
- 93 achievements、27 个协调目标、3 档协调难度，episodes 可达 10000 步
- LLM 评测 harness 支持任意 OpenAI 兼容模型，含私有推理、广播通信与 scratchpad 机制
- 提供单文件 CleanRL 风格 MARL 训练基线与预训练 checkpoint

## 适用场景

- 评测 LLM 团队在长时程任务中的多智能体协调能力
- 训练与比较 MARL 算法（IPPO/MAPPO/PQN-VDN 等）基线
- 在相同协议下让人类与智能体游玩对比
- 按协调难度分级研究分工与通信行为

## 场景标签

`多智能体` `模型评测` `强化学习` `模型训练` · 领域:Agent 开发

## 证据(README 行号)

> L17: *Alem* is a JAX benchmark for open-ended multi-agent coordination. Building on Craftax and Multi-Agent Craftax / Cr
> L141: Alem is an **open leaderboard for multi-agent coordination**: evaluate any OpenAI-compatible model and submit your
> L205: Reference MARL training code and the LLM-agent evaluation harness live under `baselines/`. Each RL algorithm is a 

## 星数曲线

```mermaid
xychart-beta
    title "alem-world/alem-env 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-25", "2026-11-27", "2026-12-01"]
    y-axis "stars" 55 --> 59
    line [56, 57, 56, 57, 56, 57, 58, 58]
```

2026-10-29 56 → 2026-12-01 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `df288d731dab` · [字段定义](../../DATASET.md)*
