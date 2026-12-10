# pswpswpsw/nif

⭐ 77 · Jupyter Notebook · LGPL-2.1 · 推送 2026-11-16 · [GitHub](https://github.com/pswpswpsw/nif) · [官网](https://pswpswpsw.github.io/nif) · 组织维护

**科研用的时空 PDE 场网格无关降维 PyTorch 库**

Neural Implicit Flow 是针对参数化时空场的网格无关降维库，用于大规模动力系统降阶建模的前置步骤。由 ParameterNet 将时间或物理参数映射到坐标相关 ShapeNet 的权重，可直接表示自适应加密网格等任意空间坐标上的场，无需插值到均匀网格。提供训练、DDP 分布式、L-BFGS 微调、Jacobian/Hessian 层、大规模记录数据读取、剪枝与 int8 量化等示例与 9 个 Colab 教程；依赖 Python 3.10+ 与 PyTorch 2.6+，LGPL-2.1 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网格无关场表示，支持自适应加密网格数据，无需插值到均匀网格
- ParameterNet→ShapeNet 的超网络结构与子网络提取接口
- DDP 多 GPU 分布式训练与 L-BFGS 精调示例
- 剪枝、动态 int8 量化与 TorchScript 导出教程

## 适用场景

- 对参数化时空偏微分方程解场做降维以支撑降阶建模
- 处理自适应网格仿真数据而不重新插值
- 对训练好的场表示模型做压缩与 CPU 推理

## 场景标签

`科研工具` `模型量化` · 领域:学习与行业

## 证据(README 行号)

> L7: - NIF is a mesh-agnostic dimensionality reduction paradigm for parametric spatiotemporal fields. Dimensionality redu
> L9: - NIF is implemented in **PyTorch**. A ParameterNet maps time or physical parameters to the weights of a coordinate-
> L19: Python 3.10+ and PyTorch 2.6+ are required; CUDA is optional. Install from a local checkout:

## 星数曲线

```mermaid
xychart-beta
    title "pswpswpsw/nif 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-12-07", "2026-12-10"]
    y-axis "stars" 75 --> 78
    line [76, 77, 77]
```

2026-11-11 76 → 2026-12-10 77（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1289484814f2` · [字段定义](../../DATASET.md)*
