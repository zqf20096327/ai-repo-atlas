# ratschlab/DeepSpotM

⭐ 74 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/ratschlab/DeepSpotM) · [官网](https://doi.org/10.64898/2026.06.19.26356060 ) · 组织维护

**从病理切片预测全转录组虚拟空间转录组的基础模型**

DeepSpot-M 将 224x224 的 H&E 病理图像切片映射为空间基因表达，使用 LoRA 适配的病理骨干网络与 cross-attention 基因解码器，基因以可查询嵌入表示，可零样本预测训练中未见过的基因。提供 PyPI 包与命令行示例，支持从整张切片生成 .h5ad 输出供 scanpy/squidpy 使用，并附带 TCGA 数据集与教程。声明仅供研究使用，不用于临床或诊断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一模型预测约 19k 基因的全转录组表达，支持零样本预测未见基因
- 命令行脚本读取整张切片并输出 AnnData (.h5ad)，兼容 scanpy/squidpy
- 发布 TCGA 28,664 张切片、32 种癌症的虚拟空间转录组数据集
- 提供 HuggingFace 模型权重与端到端教程 notebook

## 适用场景

- 从 H&E 病理切片生成基因表达的空间分布图
- 为切片批量预测特定标记基因
- 下载 TCGA 虚拟空间转录组图谱做下游分析

## 场景标签

`多模态` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L23: We introduce DeepSpot-M, a multimodal foundation model that maps a histology image tile to
> L35: **Fig. DeepSpot-M predicts transcriptome-wide spatial gene expression from histology.**
> L48: pip install deepspotm

## 星数曲线

```mermaid
xychart-beta
    title "ratschlab/DeepSpotM 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-12", "2026-12-13", "2026-12-22", "2026-12-23"]
    y-axis "stars" 66 --> 75
    line [67, 68, 69, 73, 74, 74]
```

2026-11-24 67 → 2026-12-23 74（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c2ab91e82d94` · [字段定义](../../DATASET.md)*
