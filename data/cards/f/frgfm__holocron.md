# frgfm/holocron

⭐ 327 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/frgfm/holocron) · [官网](https://frgfm.github.io/holocron) · 个人维护

**面向 CV 研究者的 PyTorch 组件与紧凑视觉模型库**

以 PyTorch 类与模型构建器形式提供计算机视觉组件：层（激活/卷积/注意力/池化）、损失函数（Focal、DiceLoss、PolyLoss 等）、优化器（Muon、Lion、AdaBelief、AdEMAMix 等）及分类/检测/分割模型实现。图像分类提供已发布的 Imagenette/ImageNet-1K 检查点与延迟基准；目标检测标注为实验性且未发布预训练检查点。附 Gradio demo、Docker 部署的 FastAPI 分类服务、参考训练脚本与 Core ML 导出路径。用户为使用 PyTorch 的 CV 开发者与研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供层/损失/优化器/模型四类可插入训练循环的 PyTorch 组件
- 图像分类提供已发布检查点、指标与 CPU/MPS 延迟基准表
- 支持 8-bit Core ML 导出以在 iPhone 离线运行紧凑 OCR 模型
- 提供 Gradio demo、Docker 化 FastAPI 分类 API 与参考训练脚本

## 适用场景

- 给自己的 PyTorch 训练循环换用新损失函数或优化器
- 微调小型分类器并部署到移动端离线运行
- 用参考脚本在公开数据集上训练分类/检测/分割模型
- 通过 FastAPI 模板把模型包装成 REST 接口

## 场景标签

`目标检测` `微调` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L39: Holocron is a PyTorch library of computer vision layers, losses, optimizers and compact models from recent papers.
> L45: - **Alongside timm and torchvision:** use those for a wide choice of ImageNet-pretrained models. Holocron's layers,

## 星数曲线

```mermaid
xychart-beta
    title "frgfm/holocron 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 326 --> 328
    line [327, 327]
```

2026-12-01 327 → 2026-12-31 327（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ec0000cf9baa` · [字段定义](../../DATASET.md)*
