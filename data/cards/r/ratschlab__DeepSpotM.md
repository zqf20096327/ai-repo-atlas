# ratschlab/DeepSpotM

⭐ 68 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/ratschlab/DeepSpotM) · [官网](https://doi.org/10.64898/2026.06.19.26356060 ) · 组织维护

**从病理图像预测全转录组空间基因表达的科研模型**

DeepSpot-M 是一个多模态基础模型，将 224x224 的 H&E 染色病理图像切片映射到空间基因表达，可预测约 19k 基因面板，包括训练时未见过的基因（零样本预测）。模型通过 LoRA 适配的病理骨干网络与交叉注意力基因解码器实现。以 PyPI 包发布，提供 Python API 与命令行脚本（整张切片转 .h5ad），附 TCGA 教程 notebook。限研究用途，禁止临床或诊断使用；许可证为 PolyForm NC（非商业）。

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

- 从 H&E 图像切片预测转录组级空间基因表达，支持零样本基因预测
- predict_genes 接口可只计算指定基因以加速推理
- 附 28,664 张 TCGA 切片、32 种癌症类型的虚拟空间转录组数据集
- 提供 predict_wsi.py 与 predict.py 命令行示例及 TCGA-SKCM 教程 notebook

## 适用场景

- 对 H&E 病理切片生成全转录组空间基因表达预测
- 在无空间转录组数据的病理样本上推断标记基因的空间分布
- 将预测结果导入 scanpy/squidpy 做下游分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L23: We introduce DeepSpot-M, a multimodal foundation model that maps a histology image tile to
> L35: **Fig. DeepSpot-M predicts transcriptome-wide spatial gene expression from histology.**
> L43: > ⚠️ **Research use only. Not for clinical or diagnostic use.**

## 星数曲线

```mermaid
xychart-beta
    title "ratschlab/DeepSpotM 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-20", "2026-11-21", "2026-11-23", "2026-12-02", "2026-12-07"]
    y-axis "stars" 58 --> 69
    line [59, 61, 62, 63, 65, 67, 68, 68]
```

2026-11-07 59 → 2026-12-07 68（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c9dea5e31830` · [字段定义](../../DATASET.md)*
