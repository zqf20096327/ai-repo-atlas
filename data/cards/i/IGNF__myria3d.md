# IGNF/myria3d

⭐ 302 · Python · BSD-3-Clause · 推送 2026-12-17 · [GitHub](https://github.com/IGNF/myria3d) · [官网](https://ignf.github.io/myria3d/) · 组织维护

**面向航空激光雷达点云的深度学习语义分割库**

基于 PyTorch 的深度学习库，聚焦大规模高密度航空激光雷达点云的多类语义分割：实现 3D 分割网络的训练，并在拟合时内置优化的数据处理与评估逻辑；支持对未见过的点云做推理，可在完整点云上计算单类 IoU 以获得可靠评估。基于 PyTorch-Geometric 数据格式，结构源自依赖 Hydra 与 PyTorch-Lightning 的实验模板。为法国 Lidar HD 项目而建，Release 资产附带训练好的模型与推理配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 大规模高密度航空点云的多类语义分割训练与推理
- 完整点云上的单类 IoU 评估逻辑
- 基于 PyTorch / PyTorch-Lightning / Hydra 的可配置实验结构
- Production Release 附带训练模型与推理配置文件

## 适用场景

- 对法国 Lidar HD 类 10 点/平方米航空点云做地物分类（地面/植被/建筑等）
- 训练和评估 3D 点云分割神经网络
- 对未见的大规模点云执行分割推理

## 场景标签

 · 领域:遥感/地理信息/深度学习

## 证据(README 行号)

> L10: Myria3D is a deep learning library designed with a focused scope: the multiclass semantic segmentation of large sca
> L12: The library implements the training of 3D Segmentation neural networks, with optimized data-processing and evaluati

## 星数曲线

```mermaid
xychart-beta
    title "IGNF/myria3d 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 298 --> 304
    line [299, 300, 301, 302, 303, 302, 302]
```

2026-11-24 299 → 2026-12-23 302（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a01315aca447` · [字段定义](../../DATASET.md)*
