# lcmd-epfl/MolCraftDiffusion

⭐ 21 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/lcmd-epfl/MolCraftDiffusion) · [官网](https://pregHosh.github.io/MolCraftDiffusion/) · 组织维护

**3D 分子生成与性质预测的统一计算化学框架**

以 Hydra 配置栈与单一 CLI（MolCraftDiff）整合 35+ 种 3D 生成与预测架构，覆盖 8+ 计算化学领域：从头 3D 扩散、显式键流匹配、基于口袋的药物设计、构象集合、过渡态生成、光谱到 3D 解析、性质预测与 SSL3D。模型经 `_target_` 组合接入共享核心引擎，切换任务只需改配置。支持训练/微调（EMA、LoRA）、批量预测、生成后分析（优化、对接、偏差审计），提供 Colab 快速开始、文档与 12 篇教程笔记本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35+ 架构经 Hydra `_target_` 配置接入统一 CLI，切换任务仅需改配置
- SHA-256 校验的 Model Zoo CLI（list/fetch/config）管理权重与示例配置
- 三种数据表示（pointcloud/pyg/graph3d）覆盖全部分子任务
- 统一 CLI 覆盖 train/generate/predict/eval-predict/analyze/data/zoo 七类命令

## 适用场景

- 从头生成或按口袋条件生成 3D 配体分子
- 批量预测分子性质并评估 MAE/RMSE/R²
- 训练或微调扩散/流匹配模型于自有 XYZ 数据集
- 从 IR/Raman/NMR 光谱推断 3D 分子结构

## 场景标签

`教程课程` `微调` · 领域:学习与行业

## 证据(README 行号)

> L24: **MolCraftDiffusion** brings **35+ 3D generative and predictive architectures** spanning **8+ computational chemist
> L89: |`MolCraftDiff generate`|Sample 3D molecules across all paradigms (unconditional, CFG/GG/Bandpass, inpaint/outpaint
> L91: |`MolCraftDiff predict`|Batch 3D property prediction from `.xyz`, `.sdf`, or ASE `.db` inputs|

## 星数曲线

```mermaid
xychart-beta
    title "lcmd-epfl/MolCraftDiffusion 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-20"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-21 20 → 2026-12-20 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dafe990b1b75` · [字段定义](../../DATASET.md)*
