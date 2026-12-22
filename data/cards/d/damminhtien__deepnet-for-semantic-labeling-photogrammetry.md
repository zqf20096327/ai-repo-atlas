# damminhtien/deepnet-for-semantic-labeling-photogrammetry

⭐ 22 · Jupyter Notebook · 推送 2026-11-10 · [GitHub](https://github.com/damminhtien/deepnet-for-semantic-labeling-photogrammetry) · [官网](https://damminhtien.github.io/deepnet-for-semantic-labeling-photogrammetry/) · 个人维护

**航拍影像语义分割研究项目：Potsdam/Vaihingen 配方对比与误差分析**

一个研究型项目，围绕 Potsdam 数据集的语义分割展开：源数据校验（发现历史文件波段编目错误）、场景感知的数据划分（18/6/14）、四套分割系统（DINOv3/PSPNet/DINOv2+SAM LoRA）的精度与耗时对比，以及全场景错误分析（混淆矩阵、失效样例）。贡献定位为工程管线与实证配方比较而非新算法；提供标准库即可复现的指标核验脚本，四个最终权重发布于 Hugging Face，不含影像与标签，仓库未声明代码许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DINOv3-B/16 + verified RGB 单模型：六类 mIoU 81.09%、OA 92.04%（14 场景）
- 源数据审计：发现 IRRG 编目文件实际为 NIR/green/blue 波段映射
- 四系统同条件对比（相同缓存、划分、标签、512×512 窗口、stride 256）
- 指标复现仅需 Python 标准库，权重发布于 Hugging Face 并附哈希

## 适用场景

- 复现或核验 Potsdam 分割基准指标
- 研究遥感语义分割中精度与推理耗时的权衡
- 查阅哪些数据/训练改动未带来验证集提升

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Research portfolio | Semantic segmentation of aerial imagery, from verified pixels to full-scene evaluation.**
> L13: |**DINOv3-B/16 · verified RGB · single model**|**81.09%**|**92.04%**|14 historical scenes · 467.9M pixels|
> L124: Checks verify public metrics and evidence. Four final weights are released on Hugging Face, with hashes and reuse 

## 星数曲线

```mermaid
xychart-beta
    title "damminhtien/deepnet-for-semantic-labeling-photogrammetry 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-23 22 → 2026-12-22 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4114a3521c89` · [字段定义](../../DATASET.md)*
