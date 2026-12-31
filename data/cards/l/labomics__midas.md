# labomics/midas

⭐ 76 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/labomics/midas) · 组织维护

**单细胞多模态数据整合库：马赛克数据转补全批次校正矩阵**

MIDAS 算法的 PyTorch 实现（Nature Biotechnology 2024），将原始马赛克单细胞多模态数据转换为补全后的、批次校正的矩阵与解耦的潜表示。支持 RNA/ADT/ATAC 模态及可配置扩展、跨批次知识迁移（微调预训练参考模型）、基于 PyTorch Lightning 的多 GPU 训练与 TensorBoard 可视化。提供内置 PBMC 示例数据集与 Colab 快速入门，输出兼容 scanpy 下游分析。用户为单细胞多组学研究者。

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

- 马赛克整合：处理不同批次测量不同模态组合的数据集
- 模型推导的模态补全与批次校正
- 知识迁移：在查询数据集上微调预训练参考模型
- 基于 PyTorch Lightning 的多 GPU DDP 训练与 TensorBoard 集成

## 适用场景

- 整合不同批次测量模态不一致的单细胞多组学数据
- 补全数据集中缺失的模态（如仅测 RNA 的批次补 ATAC）
- 去除批次间技术差异并做下游聚类与 UMAP 分析
- 将预训练参考模型迁移到自己的查询数据集

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  MIDAS turns raw mosaic single-cell multimodal data into imputed , batch-corrected matrices and disentangled latent 
> L18: * **Mosaic integration** — handle datasets where different batches measure different modality combinations (e.g. so

## 星数曲线

```mermaid
xychart-beta
    title "labomics/midas 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-31"]
    y-axis "stars" 74 --> 77
    line [75, 76, 76]
```

2026-12-01 75 → 2026-12-31 76（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6ef1b5e059fe` · [字段定义](../../DATASET.md)*
