# HappyFox001/CleanJepa

⭐ 393 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/HappyFox001/CleanJepa) · 个人维护

**面向 ML 研究者的纯 PyTorch JEPA 与潜在世界模型库**

以纯 PyTorch 实现多种 JEPA 与潜在世界模型方法（LeWM、LpWM、I-JEPA、V-JEPA、DINO-WM、V-JEPA 2-AC、LeWAM、VICReg），每个配方一个文件包含完整训练循环，仅依赖 torch，无 trainer 类与配置系统。提供可复用的编码器、预测器、正则化器与规划器模块（CEM/MPC/梯度规划），支持 SDPA flash attention、torch.compile、混合精度与 torchrun 多 GPU。库发布于 PyPI，配方脚本保留在仓库中，附 Grid9 六级基准与博客评测。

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

- 每配方单文件完整训练循环，仅依赖 torch
- 多种 JEPA/世界模型方法实现（I-JEPA、V-JEPA、DINO-WM 等 9 种）
- 支持 torch.compile、混合精度、torchrun 多 GPU
- 在单张 RTX 3060 上可在分钟级完成 Grid9 训练

## 适用场景

- 为自监督表征学习研究复现或改造 JEPA 方法
- 基于世界模型做基于动作搜索的规划实验
- 将编码器、预测器等模块作为库引入自己的 PyTorch 项目

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5:  Readable, hackable JEPAs and latent world models in plain PyTorch.
> L24: - **Plain PyTorch.** Only `torch`. No trainer classes, no config system, no custom runtime.
> L65:  LeWM <code>train_wm.py --preset lewm</code> <code>ViTEncoder</code> · <code>ARPredictor</code> · <code>SIGReg</cod

## 星数曲线

```mermaid
xychart-beta
    title "HappyFox001/CleanJepa 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 38 --> 425
    line [70, 162, 280, 393]
```

2026-12-03 70 → 2026-12-06 393（+323）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8554a389b4cb` · [字段定义](../../DATASET.md)*
