# DotWang/HKNAS

⭐ 13 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/DotWang/HKNAS) · 个人维护

**面向高光谱影像分类的神经架构搜索模型实现（论文复现）**

TNNLS 2023 论文 HKNAS 的官方 PyTorch 实现，通过超核（Hyper Kernel）神经架构搜索处理高光谱影像分类任务，提供 1-D HK-CLS 与 3-D HK-CLS 两种分类模式及 3-D HK-SEG 语义分割模式，覆盖搜索、训练、验证、测试与预测流程。使用方式为克隆仓库后在对应目录运行 main.py，依赖 PyTorch 1.9 与 Python 3.8，示例基于 WHU-Hi-HongHu 数据集，3-D 模式需在 main.py 中设置卷积形式。面向遥感与计算机视觉研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 1-D/3-D 分类（HK-CLS）与 3-D 分割（HK-SEG）三种模型模式
- 覆盖搜索、训练、验证、测试、预测完整流程
- 支持通过命令行参数配置 block_num/layer_num 等结构参数

## 适用场景

- 复现 HKNAS 论文的高光谱影像分类实验
- 在高光谱数据集上做语义分割研究
- 作为神经架构搜索在遥感影像上的研究参考

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: ### Pytorch implementation of our paper for Neural Architecture Search based hyperspectral image classification.
> L18: 4. Search, Training, Validation, Testing and Predicion (Taka an example of WHU-Hi-HongHu dataset):

## 星数曲线

```mermaid
xychart-beta
    title "DotWang/HKNAS 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-23 13 → 2026-12-25 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ae9352ebeb5c` · [字段定义](../../DATASET.md)*
