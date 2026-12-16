# HappyFox001/CleanJepa

⭐ 638 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/HappyFox001/CleanJepa) · 个人维护

**面向 ML 研究者的纯 PyTorch JEPA 与潜空间世界模型框架**

以 PyTorch 实现的图像、视频与多模态 JEPA 及动作条件世界模型库，覆盖 I-JEPA、V-JEPA、LeWM、DINO-WM 等方法族。通过注册表与 YAML 配置组合编码器、掩码器、预测器、目标函数与规划器；recipes/ 目录提供显式训练脚本，无隐藏 Trainer 类。支持 from_pretrained 加载 Meta 官方权重、torch.compile、BF16/FP8、DDP/FSDP2 及可选 Triton 内核。要求 Python 3.10+ 与 PyTorch 2.1+，以 PyPI 包或源码安装。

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

- 组合式设计：encoders/masking/predictors/objectives/planners 注册表 + YAML 配置
- 一行 from_pretrained 加载 Meta I-JEPA、V-JEPA、V-JEPA 2、V-JEPA 2-AC 官方权重
- 支持 torch.compile、BF16/FP8、DDP/FSDP2 与可选 Triton 内核
- 提供线性/kNN/Attentive/Dense 探针、检索评估与规划基准脚本

## 适用场景

- 在 ImageNet 上预训练图像 JEPA 并做冻结特征探针评估
- 训练动作条件潜空间世界模型并进行 CEM/MPPI 等规划
- 在自有视频或多模态数据上复现 JEPA 类自监督方法

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5:  Readable, modular PyTorch framework for general representation JEPAs and latent world models.
> L19: CleanJepa builds **image, video, and multimodal JEPAs** alongside **action-conditioned latent world models**:
> L22: - **Orthogonal & composable.** Mix encoders, maskers, predictors, objectives, and optimizers via registries and fla

## 星数曲线

```mermaid
xychart-beta
    title "HappyFox001/CleanJepa 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 20 --> 622
    line [70, 162, 280, 393, 442, 451, 460, 473, 446, 473, 489, 572]
```

2026-12-03 70 → 2026-12-16 572（+502）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `06b21d39f46e` · [字段定义](../../DATASET.md)*
