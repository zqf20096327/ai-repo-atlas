# mist-medical/MIST

⭐ 57 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/mist-medical/MIST) · 组织维护

**给医学影像研究者用的 3D 分割端到端训练与推理框架**

MIST 覆盖从原始 NIfTI 文件到训练完成模型与评估预测的完整流程，提供 analyze→preprocess→train→evaluate→predict→postprocess→rank 等命令式流水线。默认参数开箱即用，同时可通过配置文件控制细节；内置自动配置（间距/归一化/crop/patch size）、五折交叉验证、PyTorch DDP 多卡训练、滑动窗口推理、测试时增强与多模型集成。支持 nnU-Net、MedNeXt、SwinUNETR-V2 等 8 类架构与多种复合损失函数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端流水线：从 NIfTI 原始数据到训练、推理、评估、后处理与排名
- 自动配置：从数据推断 spacing/归一化/cropping，训练时自选 patch/batch/精度
- 8 类架构（nnU-Net/ResEnc/MedNeXt/SwinUNETR-V2/Primus 等）与 8 种损失函数
- 多 GPU 训练（CUDA/ROCm）且完整流水线可在纯 CPU 运行

## 适用场景

- 用 CT/MRI 数据训练 3D 医学图像分割模型
- 对新病例批量运行分割推理并集成多模型预测
- 按 BraTS 风格对不同模型的评估结果做排名比较

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L8: MIST is a simple, scalable, end-to-end framework for 3D medical image
> L16: > runs the whole pipeline — analyze → preprocess → train → evaluate → predict →
> L66: - **Five-fold cross-validation** by default, with custom fold assignment support

## 星数曲线

```mermaid
xychart-beta
    title "mist-medical/MIST 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-25", "2026-12-03", "2026-12-04"]
    y-axis "stars" 55 --> 59
    line [58, 57, 58, 56, 57, 57]
```

2026-11-01 58 → 2026-12-04 57（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8be759bf7ff7` · [字段定义](../../DATASET.md)*
