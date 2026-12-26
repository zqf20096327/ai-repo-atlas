# brunocampos01/federated-learning-for-text-generation

⭐ 12 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/brunocampos01/federated-learning-for-text-generation) · 个人维护

**基于联邦学习的下一词预测与文本生成实验项目**

以 Shakespeare 作品为数据的联邦学习演示项目：每个剧中角色作为一个客户端，使用 TensorFlow Federated 在本地训练字符级文本生成模型，经 FedAvg 聚合更新全局模型，目标是下一词预测同时不集中化用户数据。流程覆盖数据获取（Gutenberg 1994 版莎士比亚全集，附 Internet Archive 下载脚本）、预处理、探索（n-gram、词云、LDA）与训练评估，以 Jupyter notebook 序列组织，标注 WIP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- TensorFlow Federated 中以 FedAvg 训练字符级生成模型
- 每个莎剧角色构建为独立联邦客户端（src/preprocess_shakespeare.py）
- 数据源为 Gutenberg 莎士比亚全集，提供 Internet Archive 备份下载脚本
- 以编号 notebook 序列组织从数据探索到联邦训练的流程

## 适用场景

- 学习联邦学习在文本生成中的完整流程
- 复现基于莎士比亚数据的下一词预测实验
- 了解 FedAvg 服务器-客户端参数聚合机制

## 场景标签

`模型训练` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L6: When a user is typing text on a mobile device it can be useful to suggest the next word as this will optimize typing
> L17: - Model (in progress): character-level text generation trained with Federated Averaging (FedAvg) in TensorFlow Fede

## 星数曲线

```mermaid
xychart-beta
    title "brunocampos01/federated-learning-for-text-generation 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-22", "2026-12-26"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-13 11 → 2026-12-26 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `9df81ed997b3` · [字段定义](../../DATASET.md)*
