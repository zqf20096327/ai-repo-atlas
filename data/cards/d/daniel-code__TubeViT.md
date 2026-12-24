# daniel-code/TubeViT

⭐ 95 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/daniel-code/TubeViT) · 个人维护

**TubeViT 视频分类论文的非官方 PyTorch 复现**

论文《Rethinking Video ViTs: Sparse Video Tubes for Joint Image and Video Learning》的非官方 PyTorch 实现，实现稀疏视频管（sparse tube）构建、3D sincos 位置嵌入与 ViT-B/16 权重膨胀转换。提供 click CLI 覆盖训练（纯视频与图像+视频联合训练）、评估（accuracy/top-5/AUROC/F1/混淆矩阵）与单视频推理全流程。使用 uv 管理依赖，默认以 UCF-101 为训练数据，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持从 torchvision ViT-B/16 预训练权重膨胀生成 TubeViT 权重
- 训练/评估/推理均为 click CLI 脚本
- 支持图像+视频联合训练（分离分类头、共享编码器）
- 支持 bf16-mixed 精度、梯度累积等训练选项

## 适用场景

- 在 UCF-101 上训练稀疏视频管视频分类模型
- 对单个视频文件做动作分类推理
- 复现论文中的联合图像+视频训练实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: An unofficial PyTorch implementation of TubeViT
> L17:  - [x] Inference

## 星数曲线

```mermaid
xychart-beta
    title "daniel-code/TubeViT 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 94 --> 96
    line [95, 95]
```

2026-11-25 95 → 2026-12-24 95（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5b6cc9db3ae2` · [字段定义](../../DATASET.md)*
