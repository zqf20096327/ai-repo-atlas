# logandax/CoalSeg3D

⭐ 26 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/logandax/CoalSeg3D) · 个人维护

**煤层 CT 三维裂隙分割模型与训练推理工具**

CoalSeg3D 对煤岩 X 射线 CT 体数据中的裂隙进行三维分割：先学习二维平面特征，经逐步跨维度迁移适配到相邻平面与匹配 slab，再学习三维局部连接，最终在输入网格上输出二值分割掩码。提供预训练权重、五阶段渐进训练/微调流水线、推理与评估命令（Dice、Surface Dice、连通性 F1 等指标）。基于 PyTorch 与 MONAI 构建，Python 3.11 环境，软件与权重采用 MIT 许可，但 CT 数据与标注需另行授权。适用于煤岩力学与数字岩石物理研究者。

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

- 五阶段渐进式跨维度迁移训练流水线（平面特征→体积预测）
- 提供预训练权重 CoalSeg3D.pth 与微调配置
- CLI 子命令覆盖 verify/predict/evaluate
- 内部测试集 61 个体块、8 个标本组的指标报告

## 适用场景

- 对煤岩 CT 扫描图像进行裂隙三维分割
- 在自己的裂隙数据上微调预训练三维模型
- 按 manifest 规范准备数据并跑完整训练流程

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L5: CoalSeg3D segments fractures in coal X-ray CT scans. It learns planar features, adapts them to explicit neighboring 
> L11: In a Python 3.11 environment install the matching PyTorch build and run the commands below from the repository root

## 星数曲线

```mermaid
xychart-beta
    title "logandax/CoalSeg3D 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-27", "2026-12-29"]
    y-axis "stars" 3 --> 28
    line [5, 10, 19, 24, 25, 26, 26]
```

2026-12-16 5 → 2026-12-29 26（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b1ed69ab5093` · [字段定义](../../DATASET.md)*
