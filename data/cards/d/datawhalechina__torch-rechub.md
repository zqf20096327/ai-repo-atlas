# datawhalechina/torch-rechub

⭐ 1,251 · Jupyter Notebook · MIT · 推送 2026-12-31 · [GitHub](https://github.com/datawhalechina/torch-rechub) · [官网](https://datawhalechina.github.io/torch-rechub/) · 组织维护 · 中文 README

**PyTorch 推荐系统学习与训练框架，覆盖30+召回/排序模型**

面向推荐算法学习与实践的 PyTorch 框架：模型库分召回（DSSM、YouTubeDNN、SASRec 等）、排序（DeepFM、DIN、DCN 等）、多任务（MMoE、PLE 等）及序列/生成式推荐（HSTU、TIGER、RQ-VAE）四类，每个模型配套论文与 Jupyter 示例，可在自带 Criteo/MovieLens 样例上复现训练流程。支持稀疏/稠密/序列特征组合与共享 embedding 表，召回向量可用 Annoy/Faiss/Milvus 检索，支持导出 ONNX，提供 W&B/SwanLab/TensorBoardX 实验跟踪。附 MovieLens-1M 全库召回 benchmark。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 推荐模型实现，每模型配套论文与示例
- 双塔召回向量生成，支持 Annoy/Faiss/Milvus 近邻检索
- 支持 CUDA/ROCm/华为昇腾 NPU/CPU 训练，可导出 ONNX
- 提供 MovieLens-1M 全库召回 benchmark 与复现指南

## 适用场景

- 通过 Jupyter 示例学习双塔召回与特征交互的实现
- 推荐竞赛中在同一数据划分上训练并对比 baseline 的 AUC/Recall@K
- 小团队在单机多卡上训练排序模型并导出 ONNX 用于推理服务

## 场景标签

`推荐系统` `模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L3: **Study 30+ PyTorch recommender models alongside their papers, from two-tower retrieval to generative recommendation
> L90: * **Retrieval** — DSSM, FM, FaceBookDSSM, YouTubeDNN, YouTubeSBC, MIND, SINE, ComiRec (DR and SA), GRU4Rec, SASRec,
> L91: * **Ranking** — Wide & Deep, FNN, PNN, DeepFM, NFM, xDeepFM, DCN, DCNv2, EDCN, AFM, AutoInt, FiBiNET, DeepFFM, FAT-

## 星数曲线

```mermaid
xychart-beta
    title "datawhalechina/torch-rechub 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-27", "2027-01-01"]
    y-axis "stars" 1246 --> 1254
    line [1247, 1248, 1249, 1250, 1249, 1252, 1253, 1251, 1251]
```

2026-12-03 1,247 → 2027-01-01 1,251（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b28c8cd34dda` · [字段定义](../../DATASET.md)*
