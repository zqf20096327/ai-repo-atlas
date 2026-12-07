# datawhalechina/torch-rechub

⭐ 1,248 · Jupyter Notebook · MIT · 推送 2026-12-06 · [GitHub](https://github.com/datawhalechina/torch-rechub) · [官网](https://datawhalechina.github.io/torch-rechub/) · 组织维护 · 中文 README

**PyTorch 推荐系统学习与训练框架：教学+竞赛+小团队训练**

基于 PyTorch 的推荐模型框架，收录 30+ 模型并附论文指引，覆盖检索（DSSM/YoutubeDNN/SASRec 等）、排序（DeepFM/DIN 等）、多任务（MMoE/PLE 等）与序列/生成式推荐（HSTU/TIGER/RQ-VAE）。支持稀疏、稠密与序列特征组合，双塔模型可分别生成用户/物品向量并用 Annoy/Faiss/Milvus 检索近邻，部分模型可导出 ONNX。支持 CPU 及 NVIDIA/AMD GPU、华为昇腾 NPU 训练。通过 PyPI 安装或源码运行示例，附 MovieLens-1M 检索基准。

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

- 检索、排序、多任务、生成式推荐四类共 30+ 模型实现
- 双塔向量生成与 Annoy/Faiss/Milvus 近邻检索
- 支持 CUDA、ROCm、昇腾 NPU 与 CPU 训练，可导出 ONNX
- 附 MovieLens-1M 全量检索基准与复现指南

## 适用场景

- 按 Jupyter 示例逐步学习双塔检索与特征交互的实现
- 推荐算法竞赛中在同一数据划分上训练基线并对比 AUC/Recall
- 小团队在一机多卡上训练排序模型并导出 ONNX 部署

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L3: **Study 30+ PyTorch recommender models alongside their papers, from two-tower retrieval to generative recommendation
> L21: * **Features and training** — Combine sparse, dense, and sequence features. User histories and candidate items can 
> L90: * **Retrieval** — DSSM, FaceBookDSSM, YouTubeDNN, YouTubeSBC, MIND, SINE, ComiRec (DR and SA), GRU4Rec, SASRec, NAR

## 星数曲线

```mermaid
xychart-beta
    title "datawhalechina/torch-rechub 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1233 --> 1249
    line [1234, 1240, 1241, 1242, 1243, 1244, 1245, 1243, 1242, 1243, 1244, 1245, 1247, 1248, 1248]
```

2026-11-07 1,234 → 2026-12-07 1,248（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `10f5bfff82b1` · [字段定义](../../DATASET.md)*
