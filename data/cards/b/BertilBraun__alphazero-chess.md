# BertilBraun/alphazero-chess

⭐ 12 · Python · MIT · 推送 2026-10-03 · [GitHub](https://github.com/BertilBraun/alphazero-chess) · [官网](https://bertil-braun.de/projects/alphazero/) · 个人维护

**低算力自对弈训练的 AlphaZero 风格国际象棋引擎**

在 8x RTX 4070 SUPER 消费级 GPU 上从随机初始化自对弈训练国际象棋模型的项目，不使用人类棋谱或预训练权重。架构分两层：C++ 原生引擎负责规则、搜索树与批量 TensorRT 推理，Python 负责配置、replay 摄取、分布式训练与评估。最终卷积模型对固定节点 Stockfish 13 达到 3,251 基准 Elo（100k 搜索/步），后续 12M 参数注意力网络达 3,338。训练配方含渐进模型尺寸、固定分阶段搜索预算、校准认输与量化感知推理。需 Python 3.12 与 uv，生产训练需 CUDA Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++ 原生搜索 + 批量 TensorRT INT8 推理，Python 分布式训练
- 自对弈从随机初始化训练，无人类棋谱与预训练权重
- 同一运行时支持 Go 7x7/9x9 棋盘
- 同一引擎驱动浏览器对弈与 UCI/Lichess 接入

## 适用场景

- 在消费级 GPU 上复现或扩展 AlphaZero 式自对弈训练
- 通过 UCI 接入 Lichess 与模型对弈
- 研究自对弈训练在低算力预算下的效率配方

## 场景标签

`强化学习` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L4: loop is engineered for efficiency? This project trained chess models from random initialization through self-play,
> L95: The native C++ engine owns chess rules, search trees, game state, and batched neural inference.
> L96: The Python runtime owns typed configuration, replay ingestion, distributed training, publication,

## 星数曲线

```mermaid
xychart-beta
    title "BertilBraun/alphazero-chess 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-24", "2026-12-28", "2027-01-01"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-13 10 → 2027-01-01 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `6b4afc68085c` · [字段定义](../../DATASET.md)*
