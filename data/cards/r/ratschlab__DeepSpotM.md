# ratschlab/DeepSpotM

⭐ 68 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/ratschlab/DeepSpotM) · [官网](https://doi.org/10.64898/2026.06.19.26356060 ) · 组织维护

**从H&E病理图像预测全转录组空间基因表达的多模态基础模型**

多模态基础模型，将224x224 H&E病理图像切片映射到空间基因表达。架构上用LoRA适配的病理基础模型做图像编码，通过cross-attention基因解码器与基因路由超网络生成基因特异性输出投影，基因以可查询嵌入表示从而支持零样本预测训练时未见过的基因。以pip包发布，模型与配置托管于HuggingFace，附WSI整片预测脚本、tile预测脚本与TCGA端到端教程。声明仅限研究用途，不得用于临床或诊断；许可为PolyForm NC拆分许可。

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

- 单模型预测约19k基因面板，支持训练未见基因的零样本预测
- 基因路由超网络基于DNA/RNA/蛋白/单细胞/文本基础模型的冻结嵌入生成投影
- 提供WSI整片到.h5ad（AnnData）的命令行预测脚本，兼容scanpy/squidpy
- 附带TCGA 28,664张切片、32种癌症的虚拟空间转录组图谱数据集

## 适用场景

- 从H&E切片生成虚拟空间转录组数据供下游生信分析
- 指定目标基因（如BRAF、CD3D）快速预测其空间表达
- 在TCGA图谱基础上复现或扩展癌症表达图谱研究

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L23: We introduce DeepSpot-M, a multimodal foundation model that maps a histology image tile to
> L48: pip install deepspotm
> L43: > ⚠️ **Research use only. Not for clinical or diagnostic use.**

## 星数曲线

```mermaid
xychart-beta
    title "ratschlab/DeepSpotM 星数(近 9 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-20", "2026-11-21", "2026-11-23", "2026-12-02", "2026-12-03"]
    y-axis "stars" 58 --> 69
    line [60, 59, 61, 62, 63, 65, 67, 68, 68]
```

2026-10-31 60 → 2026-12-03 68（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4253a4f47976` · [字段定义](../../DATASET.md)*
