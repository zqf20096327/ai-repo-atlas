# MechaFauna-ai/Falcata

⭐ 45 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/MechaFauna-ai/Falcata) · [官网](https://docs.mechafauna.ai/Falcata/) · 组织维护

**面向 NVIDIA GPU 的梯度提升树/随机森林/表格 AutoML 库**

CUDA-native 的表格学习库，提供 leaf-wise 梯度提升树、随机森林与 DiverseEnsemble 树家族 AutoML：训练循环按层级批并行 GPU kernel 组织，支持量化训练（stochastic/fixedpoint 两种模式）、GPU 原生推理与 SHAP 计算、无损森林压缩导出（QuickScorer/ONNX/PMML/FPGA RTL 等）。跨 GPU 型号按种子位级可复现，由本地 GPU 回归门禁套件在每次合并与夜间运行校验。提供 Python/C/R/CLI API 与文档站。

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

- 层级批并行 GPU kernel 训练与 GPU 原生推理（含 TreeSHAP 与 SHAP 交互）
- 量化训练两种模式，跨 GPU 型号位级可复现
- DiverseEnsemble 批量训练多树家族 AutoML 并编译为单一 Booster
- 零 Python 依赖导出 ONNX/Treelite/PMML/FPGA Verilog RTL

## 适用场景

- 在 NVIDIA GPU 上训练表格数据的梯度提升/随机森林模型
- 表格 AutoML：自动训练并筛选多样化树集成
- 将训练好的森林模型压缩部署或导出为 ONNX/PMML/FPGA RTL

## 场景标签

 · 领域:机器学习/表格数据建模

## 证据(README 行号)

> L11: Falcata is a CUDA-native library for gradient boosted decision trees, random
> L12: forests (`boosting="rf"`), and pure-tree / hybrid tabular AutoML

## 星数曲线

```mermaid
xychart-beta
    title "MechaFauna-ai/Falcata 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 41 --> 46
    line [42, 44, 45]
```

2026-12-26 42 → 2026-12-28 45（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cbef26359486` · [字段定义](../../DATASET.md)*
