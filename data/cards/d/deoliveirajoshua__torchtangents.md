# deoliveirajoshua/torchtangents

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/deoliveirajoshua/torchtangents) · 个人维护

**给 PyTorch 开发者提供无限宽 NNGP/NTK 精确计算的库**

PyTorch 原生库，将标准 torch.nn.Module 网络提升为闭式、可自动微分的无限宽 NNGP 与 NTK 核，无需重写架构。提供四个子模块：可即插即用的有状态层、函数式核构造（stax）、已有模型的自动转换（convert）、以及闭式无限宽训练与 GP 推断（predict）。支持 eager 模式与 torch.compile 加速、按批计算核矩阵。要求 Python≥3.9、PyTorch≥2.2、NumPy≥1.20；支持 CPU 与 NVIDIA GPU，自称是 Google 已归档 JAX neural-tangents 的 PyTorch 后继者，工作已被 NeurIPS 2026 OPT workshop 接收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 将 torch.nn.Module 提升为闭式无限宽 NNGP/NTK 核，无需架构重写
- 支持有状态层与函数式（stax）两种构造方式
- 闭式无限宽训练与 GP 推断，无需运行优化循环
- 支持 mini-batch 核计算与 torch.compile 加速

## 适用场景

- 在不重写模型的前提下计算现有 PyTorch 模型的经验 NTK
- 用解析核做无限宽极限下的训练预测或 GP 推断
- 在 GPU 上分批计算大规模数据集的 NTK 矩阵

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: TorchTangents: Neural Tangent Kernels in PyTorch
> L20: **TorchTangents** (`torchtangents`) is a **PyTorch-native** library for exact infinite-width NNGP and NTK computati
> L58: |**`torchtangents.predict`**|Closed-form infinite-width training & Bayesian GP inference (`gp_inference`, `gradient

## 星数曲线

```mermaid
xychart-beta
    title "deoliveirajoshua/torchtangents 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `faa7cee6b353` · [字段定义](../../DATASET.md)*
