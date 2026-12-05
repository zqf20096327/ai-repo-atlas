# HappyFox001/CleanJepa

⭐ 280 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/HappyFox001/CleanJepa) · 个人维护

**面向 ML 研究者的纯 PyTorch JEPA 与潜在世界模型库**

以纯 PyTorch 实现 JEPA 与潜在世界模型家族（LeWM、LpWM、I-JEPA、V-JEPA、DINO-WM 风格），全库约 2,000 行，唯一依赖为 torch。每个训练脚本为单文件，训练循环完整可见；提供编码器、预测器、防坍缩正则器、规划器与评估工具等可复用模块。支持 SDPA flash attention、torch.compile、混合精度、fused AdamW 与 torchrun 多 GPU 训练。世界模型通过 CEMSolver、MPPISolver 或 GradientPlanner 规划，各 recipe 在 docstring 中列出与官方实现的差异。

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

- 约 2,000 行代码，torch 为唯一依赖
- 每种方法一个训练脚本文件，循环从数据到 optimizer.step() 全程可见
- 支持 LeWM/LpWM/I-JEPA/V-JEPA/DINO-WM/VICReg 多种 recipe
- SDPA flash attention、torch.compile、混合精度与 torchrun 多 GPU

## 适用场景

- 复现和阅读 JEPA 系列与世界模型的训练实现
- 在合成或 HDF5 格式数据上训练潜在世界模型并探针评估
- 基于潜在状态做 CEM/Mppi/梯度规划实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5:  Readable, hackable JEPAs and latent world models in plain PyTorch.
> L24: The library is about 2,000 lines with `torch` as its only dependency, and every training script is
> L22: CleanJepa implements this family in plain PyTorch, in the spirit of

## 星数曲线

```mermaid
xychart-beta
    title "HappyFox001/CleanJepa 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 49 --> 301
    line [70, 162, 280]
```

2026-12-03 70 → 2026-12-05 280（+210）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c5f34f5457b2` · [字段定义](../../DATASET.md)*
