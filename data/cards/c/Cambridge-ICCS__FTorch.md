# Cambridge-ICCS/FTorch

⭐ 213 · Fortran · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Cambridge-ICCS/FTorch) · [官网](https://cambridge-iccs.github.io/FTorch/) · 组织维护

**让 Fortran 代码直接调用 PyTorch ML 模型的库**

FTorch 提供 Fortran 绑定，使用户将 Python/PyTorch 训练的模型以 TorchScript 格式导出后在 Fortran 代码中直接运行，覆盖模型加载与推理调用。支持 CPU 与多种 GPU 后端（CUDA、HIP、MPS、XPU）及多设备运行，在 UNIX 和 Windows 上测试。通过 CMake 从源码构建安装，要求 Fortran 2008、C++20 编译器及 LibTorch/PyTorch ≤2.15（因依赖 TorchScript）。由剑桥 ICCS 维护，附示例与 JOSS 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fortran 绑定直接调用 TorchScript 导出的 PyTorch 模型
- 支持 CUDA/HIP/MPS/XPU 多 GPU 后端与多设备
- 提供可修改、构建、运行的耦合示例
- CMake 构建可配置静态/共享库与测试套件

## 适用场景

- 在 Fortran 气候/物理模拟代码中嵌入训练好的 PyTorch 模型推理
- 混合 Fortran 遗留代码与 Python 训练的 ML 模型
- 在 HPC 环境（含 GPU）中运行耦合后的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L31: FTorch is a library enabling users to directly couple their PyTorch models to Fortran code.
> L122: FTorch supports running on multiple GPU hardwares including CUDA (NVIDIA),
> L168: *FTorch* is written and maintained by the ICCS

## 星数曲线

```mermaid
xychart-beta
    title "Cambridge-ICCS/FTorch 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-09", "2026-12-18"]
    y-axis "stars" 209 --> 214
    line [210, 212, 213, 213]
```

2026-11-19 210 → 2026-12-18 213（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5c61fd432d7b` · [字段定义](../../DATASET.md)*
