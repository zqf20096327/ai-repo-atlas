# OlivierBeq/papyrus-scripts

⭐ 29 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/OlivierBeq/papyrus-scripts) · 组织维护

**Papyrus 生物活性数据集的官方 Python 工具库**

面向机器学习应用的 Papyrus 大规模人工整理生物活性数据集官方工具库：从 Zenodo/4TU 下载并缓存指定版本数据，提供基于 Polars 惰性流水线的质量/来源/物种/蛋白类别/分子过滤 API，可一次性获取匹配的 UniProt 靶点、2D/3D 化合物结构与预计算描述符；支持 FPSim2/RDKit 索引的相似性与子结构检索（CPU/GPU 引擎），以及基于 PyTorch 的 QSAR/PCM/DNN 模型训练（含 y-scrambling 与重复随机种子）。附 CLI 下载/格式转换/清理命令，Python 3.11+ 与 RDKit 为必备要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 版本化数据集下载、缓存与完整性校验（Zenodo/4TU）
- 惰性 Polars 过滤 API，仅物化保留的数据
- FPSim2/RDKit 索引检索数据库，支持 CPU/GPU/自动回退引擎
- PyTorch 训练 QSAR/PCM 模型，附 y-scrambling 评估

## 适用场景

- 下载并按质量/来源/靶点筛选 Papyrus 生物活性子集用于建模
- 在数据集上做化合物相似性与子结构检索
- 训练和复现论文中的 QSAR/PCM 深度学习模型
- 将 .xz 数据转换为 Gzip 以适配其他工具

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L12: A Python library for working with **Papyrus**, a large-scale curated dataset of bioactivity data aimed at machine l
> L20: - 🧠 **DNN models**: train PyTorch-based QSAR/PCM models on curated subsets, with y-scrambling and repeated seeds.
> L116: > **Note:** for machine learning use cases, we recommend the datasets without stereochemistry (files marked "2D" a

## 星数曲线

```mermaid
xychart-beta
    title "OlivierBeq/papyrus-scripts 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-31 29 → 2027-01-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `7424b2f87ae3` · [字段定义](../../DATASET.md)*
