# rendeirolab/LazySlide

⭐ 345 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/rendeirolab/LazySlide) · [官网](https://lazyslide.rtfd.io/) · 组织维护

**数字病理 WSI 分析 Python 框架：从切片到特征与预测**

面向数字与计算病理学的 Python 框架，覆盖从原始全切片图像到组织掩膜、切片分块、基础模型特征提取、细胞分割与零样本预测的完整流程。结果以 SpatialData 格式存储，可直接接入 scanpy、anndata、squidpy 等 scverse 工具。支持 SVS、NDPI、MRXS、DICOM、CZI 等多种切片格式，提供 30+ 病理基础模型与视觉语言模型的接口，并随附供编码代理使用的 Agent Skill。有 Nature Methods 论文与预印本。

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

- 30+ 病理基础模型特征提取（UNI、Virchow、Prov-GigaPath、H-optimus 等）及任意 timm 模型
- 零样本分类/分割、切片描述、文本搜索（CONCH、PLIP、TITAN 等）
- 结果以 SpatialData 存储，接入 scverse 生态
- 随附编码代理可用的 Agent Skill 与 llms.txt 机器可读文档索引

## 适用场景

- 从病理全切片提取基础模型特征做下游分析
- 对 WSI 做组织检测、分块与质控
- 用 InstanSeg/Cellpose 做细胞分割
- 把形态学结果与基因表达数据联合分析

## 场景标签

`目标检测` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L19: LazySlide is a Python framework for whole slide image (WSI) analysis in digital and computational pathology. From a
> L24: - **Pathology foundation models**: tile features from 30+ models (UNI, Virchow, Prov-GigaPath, H-optimus, …) or any
> L26: - **Vision-language models**: zero-shot classification and segmentation, slide captioning, text search (CONCH, PLIP

## 星数曲线

```mermaid
xychart-beta
    title "rendeirolab/LazySlide 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 332 --> 346
    line [333, 335, 338, 339, 340, 341, 342, 343, 344, 345, 345]
```

2026-12-03 333 → 2027-01-02 345（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0d1aea4f2c38` · [字段定义](../../DATASET.md)*
