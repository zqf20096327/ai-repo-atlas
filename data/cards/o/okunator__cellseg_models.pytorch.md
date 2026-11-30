# okunator/cellseg_models.pytorch

⭐ 110 · Python · MIT · 推送 2026-11-01 · [GitHub](https://github.com/okunator/cellseg_models.pytorch) · [官网](https://okunator.github.io/cellseg_models.pytorch/) · 个人维护

**给数字病理/显微图像研究者用的细胞核实例分割 PyTorch 库**

基于 PyTorch 的 2D 细胞/细胞核实例分割库，包含 HoVer-Net、Cellpose、Omnipose、Stardist、CellViT-SAM、InstanSeg 六个编码器-解码器模型家族及配套后处理方法，支持可配置编码器/解码器/预测头、细胞类型分类与可选组织分割，可对单图、滑动窗口和整张切片推理，并提供训练所需的数据集、变换、损失与指标，全部模型支持 ONNX 导出。预训练权重通过 CSMP Hub（Hugging Face）下载。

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

- 六个模型家族（HoVer-Net/Cellpose/Omnipose/Stardist/CellViT-SAM/InstanSeg）
- 预训练 checkpoint 经 CSMP Hub 分发
- 支持单图、滑动窗口与 whole-slide 图像推理
- 全部模型支持 ONNX 导出

## 适用场景

- 对病理切片或显微图像做细胞/细胞核实例分割
- 用自备数据集训练微调分割模型
- 将分割模型导出 ONNX 部署

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L18: **cellseg-models.pytorch** is a library built upon PyTorch that contains multi-task encoder-decoder architectures a
> L26: - Six model families for cell and nuclei instance segmentation.
> L30: - Inference on individual images, sliding windows and whole-slide images.

## 星数曲线

```mermaid
xychart-beta
    title "okunator/cellseg_models.pytorch 星数(近 2 点)"
    x-axis ["2026-10-28", "2026-11-30"]
    y-axis "stars" 109 --> 111
    line [110, 110]
```

2026-10-28 110 → 2026-11-30 110（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f450a5240365` · [字段定义](../../DATASET.md)*
