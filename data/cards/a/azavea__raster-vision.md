# azavea/raster-vision

⭐ 2,248 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/azavea/raster-vision) · [官网](https://docs.rastervision.io) · 组织维护

**面向开发者与遥感分析者的卫星/航拍影像深度学习库与框架**

Raster Vision 是一个开源 Python 库与框架，用于在卫星、航拍及其他大幅面影像（含斜视无人机影像）上构建计算机视觉模型。以库形式提供读取地理参考数据、训练模型、预测并输出地理参考结果的全流程工具；以低代码框架形式提供可重复配置的机器学习流水线（分析数据、生成训练切片、训练、预测、评估、打包部署），支持芯片分类、目标检测与语义分割，后端基于 PyTorch，并支持 AWS Batch 与 SageMaker 云端实验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置芯片分类、目标检测与语义分割支持，后端使用 PyTorch
- 库与低代码框架双形态：开发者可深度定制，非专家仅需配置少量参数
- 流水线输出打包的模型文件与配置便于部署
- 支持 AWS Batch 与 AWS SageMaker 云端实验运行

## 适用场景

- 对卫星或航拍影像做语义分割与目标检测
- 以低代码方式配置可重复的遥感深度学习实验
- 在云端批量运行遥感模型训练与评估流水线
- 将训练好的模型打包部署做地理参考预测

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L10: Raster Vision is an open source Python **library** and **framework** for building computer vision models on satelli
> L16: **As a library**, Raster Vision provides a full suite of utilities for dealing with all aspects of a geospatial dee
> L18: **As a low-code framework**, Raster Vision allows users (who don't need to be experts in deep learning!) to quickly

## 星数曲线

```mermaid
xychart-beta
    title "azavea/raster-vision 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-20", "2026-11-26", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2241 --> 2249
    line [2242, 2246, 2247, 2248, 2247, 2246, 2247, 2248, 2248]
```

2026-11-07 2,242 → 2026-12-07 2,248（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a826dc69f1e2` · [字段定义](../../DATASET.md)*
