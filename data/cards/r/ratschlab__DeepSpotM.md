# ratschlab/DeepSpotM

⭐ 73 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/ratschlab/DeepSpotM) · [官网](https://doi.org/10.64898/2026.06.19.26356060 ) · 组织维护

**从病理图像预测全转录组虚拟空间基因表达的基础模型**

多模态基础模型，将 224x224 H&E 病理图像块映射为空间基因表达：LoRA 适配的病理基础骨干对图像块做 token 化，交叉注意力基因解码器让基因 query 关注 patch token，基因路由超网络从 DNA/RNA/蛋白质/单细胞/文本基础模型的冻结生物嵌入生成基因特异性投影，支持零样本预测训练时未见过的基因（约 19k 基因面板）。以 PyPI 包提供，含 WSI 全片预测脚本与 TCGA-SKCM 教程；仅限研究用途，不得用于临床或诊断。许可为 PolyForm NC 的拆分许可。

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

- 从 H&E 图像块直接预测转录组范围的空间基因表达，支持零样本预测未见基因
- 附 TCGA 虚拟空间转录组图谱（28,664 张全片、32 种癌症、2.953 亿 spot）
- 提供 PyPI 安装、CLI 脚本与端到端教程 notebook
- predict_genes 可仅计算指定基因以加速推理

## 适用场景

- 从 H&E 病理切片生成虚拟空间转录组数据
- 批量处理 WSI 切片并输出 scanpy/squidpy 可用的 AnnData
- 在 TCGA-SKCM 全片上复现示例基因表达预测流程

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L23: We introduce DeepSpot-M, a multimodal foundation model that maps a histology image tile to
> L35: **Fig. DeepSpot-M predicts transcriptome-wide spatial gene expression from histology.**
> L43: > ⚠️ **Research use only. Not for clinical or diagnostic use.**

## 星数曲线

```mermaid
xychart-beta
    title "ratschlab/DeepSpotM 星数(近 8 点)"
    x-axis ["2026-11-16", "2026-11-20", "2026-11-21", "2026-11-23", "2026-12-02", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 61 --> 74
    line [62, 63, 65, 67, 68, 69, 73, 73]
```

2026-11-16 62 → 2026-12-15 73（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bb13616febc9` · [字段定义](../../DATASET.md)*
