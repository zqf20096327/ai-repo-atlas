# vorobeevich/ml-snippets-classification

⭐ 13 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/vorobeevich/ml-snippets-classification) · [官网](https://peerj.com/articles/cs-1654/) · 组织维护

**论文复现库：对机器学习代码片段做语义分类**

复现 PeerJ Computer Science 2023 论文《Machine learning code snippets semantic classification》的研究代码：基于 Code4ML 数据集（标注子集含 7,947 条片段，完整集 250 万条）训练 CodeBERT 模型对代码片段进行语义分类，提供 conda 环境搭建、数据下载脚本、YAML 配置化训练流程与论文引用信息。面向复现该研究或使用 Code4ML 数据集的科研人员，训练支持 GPU（需 CUDA 版本匹配的 PyTorch 构建）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复现 PeerJ CS 2023 论文的 CodeBERT 训练流程
- 提供原始标注数据与切分算法增广数据两种配置
- YAML 配置指定模型、训练数据、优化器与随机种子
- 配套 Code4ML 数据集的下载脚本（curl）

## 适用场景

- 复现论文中的代码片段语义分类实验
- 在 Code4ML 数据集上训练和对比分类模型
- 获取切分算法输出的增广数据进行训练

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Implementation of Machine learning code snippets semantic classification (PeerJ Computer Science, 2023).
> L40: Train CodeBERT on the original snippets with annotation score 5.

## 星数曲线

```mermaid
xychart-beta
    title "vorobeevich/ml-snippets-classification 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-21 13 → 2026-12-26 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `3fb663dcfc0d` · [字段定义](../../DATASET.md)*
