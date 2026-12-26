# mit-ll-responsible-ai/equine

⭐ 21 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mit-ll-responsible-ai/equine) · [官网](https://mit-ll-responsible-ai.github.io/equine/) · 组织维护

**PyTorch 神经网络不确定性量化库：输出校准概率与 OOD 分数**

MIT 林肯实验室维护的 Python 库，面向有监督标注任务中的深度神经网络，提供两类不确定性量化：各预测标签的校准概率，以及指示测试数据是否属于已知标签的 in-distribution 得分。实现上扩展 PyTorch 的 nn.Module 接口，通过 predict 方法同时返回类别预测与 OOD 分数。以 PyPI 包形式分发，依赖以 torch 为主，并提供文档示例与配套 web 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扩展 pytorch nn.Module，predict 方法同时返回类别预测与 OOD 分数
- 提供标签校准概率与 in-distribution 得分两类不确定性度量
- 依赖以 torch 为主，pip install equine 即可安装
- 提供文档示例与配套 web 应用

## 适用场景

- 为分类模型的每个标签输出校准概率
- 判断测试样本是否不属于模型已知的标签分布
- 在 PyTorch 训练流程中直接替换预测环节获取不确定性输出

## 场景标签

 · 领域:机器学习/不确定性量化

## 证据(README 行号)

> L17: EQUINE was created to simplify two kinds of uncertainty quantification for supervised labeling problems:
> L34: EQUINE extends pytorch's `nn.Module` interface using a `predict` method that returns both

## 星数曲线

```mermaid
xychart-beta
    title "mit-ll-responsible-ai/equine 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-27 20 → 2026-12-26 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d8c009dbb466` · [字段定义](../../DATASET.md)*
