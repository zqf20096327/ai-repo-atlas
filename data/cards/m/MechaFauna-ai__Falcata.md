# MechaFauna-ai/Falcata

⭐ 46 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/MechaFauna-ai/Falcata) · [官网](https://docs.mechafauna.ai/Falcata/) · 组织维护

**面向数据科学者的 NVIDIA GPU 梯度提升树与随机森林库**

CUDA 原生的表格机器学习库，提供梯度提升决策树、随机森林（boosting="rf"）与树型/混合表格 AutoML（DiverseEnsemble）。训练循环围绕批量级并行 GPU kernel 重建，支持量化训练、单节点多 GPU 扩展（num_gpu=N）、GPU 原生推理与无损森林压缩（QuickScorer/FENC），可导出 ONNX/PMML/Treelite/FPGA Verilog。提供 Python/C/R/CLI API。基准表格中与 XGBoost、LightGBM、CatBoost、cuML 等对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CUDA 原生 GBDT/随机森林/树型 AutoML，支持 1–8 GPU 扩展
- 量化训练模式跨 GPU 机型位级可复现
- GPU 原生推理、无损森林压缩与 CPU↔CUDA 路由
- 零依赖导出 ONNX/PMML/Treelite JSON/FPGA Verilog RTL

## 适用场景

- 在 NVIDIA GPU 上训练表格数据的梯度提升模型
- 对大规模表格数据做 AutoML 集成与模型选择
- 将训练好的树模型编译压缩后部署推理
- 需要跨 GPU 机型可复现训练结果的场景

## 场景标签

 · 领域:机器学习/表格建模

## 证据(README 行号)

> L11: Falcata is a CUDA-native library for gradient boosted decision trees, random
> L12: forests (`boosting="rf"`), and pure-tree / hybrid tabular AutoML
> L163: On the 51-dataset **TabArena-Lite (`r0f0`)** benchmark (NVIDIA RTX 5090, 0%

## 星数曲线

```mermaid
xychart-beta
    title "MechaFauna-ai/Falcata 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 41 --> 47
    line [42, 44, 45, 46, 46]
```

2026-12-26 42 → 2027-01-01 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f8492b81dd8f` · [字段定义](../../DATASET.md)*
