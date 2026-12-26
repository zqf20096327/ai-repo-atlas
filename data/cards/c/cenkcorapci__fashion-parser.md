# cenkcorapci/fashion-parser

⭐ 24 · Python · MIT · 推送 2026-11-02 · [GitHub](https://github.com/cenkcorapci/fashion-parser) · 个人维护

**基于 Mask R-CNN 的服装图像分割训练与部署工具**

基于 Mask R-CNN（ResNet-50 FPN）在 imaterialist-fashion-2019-FGVC6 数据集上训练服装分割模型的项目，支持 46 类服饰类别。提供 uv 管理的训练脚本、权重导出为 TorchScript，并通过 NVIDIA Triton Inference Server 与 Docker 部署，附带客户端推理脚本与 Python 接口。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mask R-CNN（ResNet-50 FPN）训练流程，权重按 epoch 保存为 .pth
- 模型导出 TorchScript 并经 NVIDIA Triton Inference Server 以 Docker 部署
- 提供 CLI 与 Python 客户端推理接口，输出掩码与类别分数
- 以 uv 管理依赖与运行入口

## 适用场景

- 在 FGVC6 数据集上训练服装分割模型
- 将训练好的模型导出并通过 Triton 部署推理服务
- 对单张服装图片做实例分割并获取类别分数

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L8: Fashion segmentation based on **Mask R-CNN** (ResNet-50 FPN) using the imaterialist-fashion-2019-FGVC6 dataset.
> L17: |**Serving**|NVIDIA Triton Inference Server|

## 星数曲线

```mermaid
xychart-beta
    title "cenkcorapci/fashion-parser 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `510e42f62f62` · [字段定义](../../DATASET.md)*
