# HarrisonDevane/talbot

⭐ 6 · C++ · MIT · 推送 2026-11-26 · [GitHub](https://github.com/HarrisonDevane/talbot) · [官网](https://harrisondevane.github.io/talbot/) · 个人维护

**单张消费级 GPU 从零训练的 AlphaZero 风格国际象棋引擎**

包含 C++ 自对弈引擎与 Python 训练器，通过共享 LMDB 回放缓冲区完成从随机走子开始的自对弈训练；网络为带 WDL 价值头与卷积策略头的 SE-ResNet，自对弈使用 Gumbel MCTS 与 sequential halving。v1.0 在单张 RTX 5060 Ti 上约 96 小时训练约 480 万局，不使用人类棋谱或引擎生成数据。运行引擎为完全 UCI 兼容，可接入 UCI GUI 或 Lichess bot；推理经 TensorRT 编译引擎执行。要求 NVIDIA CUDA 13.3 驱动的 GPU、Linux 与 Docker + NVIDIA Container Toolkit，训练另需 32 GB 内存并编译构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自对弈训练约 4.8M 局（约 96 小时），无人类棋谱、无引擎生成数据
- SE-ResNet + WDL 价值头与卷积策略头，Gumbel MCTS 自对弈
- 完全 UCI 兼容引擎，可对接任意 UCI GUI 并部署为 Lichess bot
- 提供本地循环赛/挑战赛框架用于消融与搜索参数调优

## 适用场景

- 在单张消费级 GPU 上复现 AlphaZero 式自对弈训练流程
- 将训练好的引擎接入 UCI GUI 或 Lichess 进行对弈
- 用本地锦标赛框架评估不同模型规模与搜索参数配置

## 场景标签

`强化学习` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: An AlphaZero-style chess engine and self-play training system, designed for training on a single PC (developed with 
> L27: - **Training:** C++ self-play engine and Python trainer sharing an LMDB replay buffer. v1.0 trained on ~4.8 million

## 星数曲线

```mermaid
xychart-beta
    title "HarrisonDevane/talbot 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-24 3 → 2026-12-31 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `99c16e654004` · [字段定义](../../DATASET.md)*
