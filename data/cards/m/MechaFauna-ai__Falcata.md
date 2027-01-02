# MechaFauna-ai/Falcata

⭐ 46 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/MechaFauna-ai/Falcata) · [官网](https://docs.mechafauna.ai/Falcata/) · 组织维护

**面向 NVIDIA/Apple GPU 的梯度提升树与随机森林库**

Falcata 是 GPU 原生的梯度提升决策树、随机森林与 AutoML 集成库，支持 NVIDIA CUDA 与 Apple Silicon Metal 两种后端，提供 Python/C/R/CLI API。核心机制包括层级批量并行 GPU 核、量化训练（stochastic/fixedpoint 两种模式，跨 GPU 位可复现）、执行规划器（cuda_plan）、单机多 GPU 扩展（Linux，NCCL）、原生 GPU 推理与无损森林压缩导出，以及 DiverseEnsemble 批量多样树 AutoML。Windows CUDA 构建仅支持单 GPU；文档覆盖安装、基准与各功能模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 原生训练：CUDA 与 Apple Silicon Metal 双后端，层级批量并行核
- 量化训练跨 GPU 位可复现，单机多 GPU 扩展（Linux，1–8 卡）
- DiverseEnsemble 批量多样树 AutoML 与无损森林压缩导出（QuickScorer/熵编码等）
- 原生 GPU 推理、TreeSHAP、多模型批量打分与 PLINK 读取

## 适用场景

- 在 NVIDIA 或 Apple GPU 上训练表格数据的梯度提升与随机森林模型
- 构建结构多样的树集成 AutoML 流水线
- 压缩训练好的森林模型用于低延迟部署推理
- 基因调控网络推断、特征选择与插补等生物信息工作流

## 场景标签

 · 领域:机器学习/表格数据建模

## 证据(README 行号)

> L5: GPU-native gradient boosted decision trees, random forests, and diverse-tree
> L12: Falcata is a GPU-native library (NVIDIA CUDA and Apple Silicon Metal) for
> L14: pure-tree / hybrid tabular AutoML (`DiverseEnsemble`): a leaf-wise learner whose

## 星数曲线

```mermaid
xychart-beta
    title "MechaFauna-ai/Falcata 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 41 --> 47
    line [42, 44, 45, 46, 46]
```

2026-12-26 42 → 2027-01-02 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `22d41f2124d8` · [字段定义](../../DATASET.md)*
