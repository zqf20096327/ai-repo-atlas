# erogol/seg-torch

⭐ 36 · Lua · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/erogol/seg-torch) · 个人维护

**Torch 深度学习图像分割训练代码库**

基于 Torch (Lua) 实现的图像分割训练代码，源自作者个人研究，在 ENet-training 与 segnet-torch 两个项目基础上改动数据加载、数据增强与内存优化，提供更通用的实现，用户只需修改 data/custom-gen.lua 与 data/custom.lua 即可接入自定义数据。提供 SegNet（encoder-decoder 端到端分割）与 EroNet（去 Batch-Normalization、用 ELU 激活，训练更快）两种模型，并在 CamVid 数据集上给出概念验证结果，示例执行脚本位于 train_scripts/。作者自述代码可能存在 bug，欢迎提交 PR；预训练模型计划发布但尚未共享。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 SegNet 与 EroNet 两种分割模型实现
- 数据加载、增强与内存优化相对前身项目有改动
- 通过修改 data/custom-gen.lua 与 data/custom.lua 适配自定义数据集
- 包含 CamVid 数据集上的示例实验结果

## 适用场景

- 在自定义数据集上训练图像分割模型
- 参考 SegNet/EroNet 的 Torch 实现进行研究

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L1: # Seg-Torch for Image Segmentation with Torch
> L9: However this code includes radical differences (such as data loading, augmentation, memory optimization) and it has 
> L17: * SegNet: Very simple encoder-decoder network, segmenting end2end

## 星数曲线

```mermaid
xychart-beta
    title "erogol/seg-torch 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-21 36 → 2026-12-25 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f0606630d6c4` · [字段定义](../../DATASET.md)*
