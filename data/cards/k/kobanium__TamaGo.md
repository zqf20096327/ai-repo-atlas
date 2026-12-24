# kobanium/TamaGo

⭐ 71 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/kobanium/TamaGo) · 个人维护 · 中文 README

**Python 围棋引擎：MCTS+神经网络生成落子**

用 Python 实现的围棋引擎，提供三种能力：基于 SGF 文件的监督学习、Gumbel AlphaZero 方法强化学习、以及用蒙特卡洛树搜索与训练后的神经网络模型生成落子。引擎以 GTP 协议运行，可接入支持 GTP 的 GUI（GoGui、Lizzie、Sabaki），支持 lz-analyze 等分析命令、搜索树可视化与 CGOS 对局测试。需要 Python 3.11 及以上，纯 CPU 可运行，训练时建议有 GPU。训练详情链接到独立文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监督学习（SGF）与 Gumbel AlphaZero 强化学习训练流水线
- GTP 引擎接口，支持 lz-analyze/lz-genmove_analyze 与 cgos-analyze 命令
- 纯 CPU 可运行，可选 GPU 加速学习与推理
- 支持 9×9 至 19×19 棋盘、超级劫规则与 Dirichlet 噪声等选项

## 适用场景

- 在支持 GTP 的围棋 GUI 中作为对弈与分析引擎
- 训练自己的围棋神经网络模型
- 接入 CGOS 服务器进行引擎对局测试

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L2: TamaGo is a Go (Weiqi, Baduk) engine implemented in Python.
> L5:  - Reinforcement learning with Gumbel AlphaZero method.
> L6:  - Move generation using Monte-Carlo tree search and a trained neural network model.

## 星数曲线

```mermaid
xychart-beta
    title "kobanium/TamaGo 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 70 --> 72
    line [71, 71]
```

2026-11-25 71 → 2026-12-24 71（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f4cf2be5c9f9` · [字段定义](../../DATASET.md)*
