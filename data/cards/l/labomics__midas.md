# labomics/midas

⭐ 76 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/labomics/midas) · 个人维护

**单细胞多模态数据的深度生成整合模型库**

MIDAS 算法的 PyTorch 实现（Nature Biotechnology 2024），以 scmidas 包发布。将马赛克式单细胞多模态原始数据转换为填补后、批次校正的矩阵及解耦的隐表示：支持不同批次测不同模态组合的数据、RNA/ADT/ATAC 开箱即用、知识迁移式微调、基于 PyTorch Lightning 的多 GPU DDP 训练与 TensorBoard 可视化。内置 1600 细胞 PBMC 快速入门数据集，可接入 scanpy 下游分析；复现论文结果的代码与数据在 reproducibility 分支。MIT 许可。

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

- 马赛克整合：处理各批次测不同模态组合的数据集
- RNA、ADT、ATAC 开箱即用，模态可配置扩展
- 填补缺失模态与跨批次批次校正
- PyTorch Lightning 多 GPU 训练与 TensorBoard 可视化

## 适用场景

- 整合多批次、模态组合不一致的单细胞多组学数据
- 用预训练参考模型微调到新的查询数据集做知识迁移
- 对单细胞数据进行批次校正后接 scanpy 聚类与 UMAP
- 复现 MIDAS 论文中的分析结果

## 场景标签

`微调` `模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  MIDAS turns raw mosaic single-cell multimodal data into imputed , batch-corrected matrices and disentangled latent 
> L18: * **Mosaic integration** — handle datasets where different batches measure different modality combinations (e.g. so

## 星数曲线

```mermaid
xychart-beta
    title "labomics/midas 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 75 --> 77
    line [76, 76]
```

2026-12-03 76 → 2027-01-02 76（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `41f67dd08470` · [字段定义](../../DATASET.md)*
