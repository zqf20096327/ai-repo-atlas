# xieguigang/sciBASIC

⭐ 80 · Visual Basic .NET · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/xieguigang/sciBASIC) · [官网](http://sciBASIC.NET/) · 个人维护

**VB.NET 科学计算运行时：数据科学、深度学习与 LLM 推理脚本化**

以 Microsoft VisualBasic.NET 编写的跨平台科学计算框架，包含 109 个库项目，运行于 .NET 10（Windows/Linux/macOS）。分层组织：核心运行时与 SIMD 数学、数据 I/O（NetCDF/HDF5/xlsx/pdf 等）、深度学习（CNN/RNN/Transformer/GNN）、经典 ML、降维、纯托管 decoder-only LLM 推理引擎、CUDA/DirectML GPU 加速、物理仿真与出版级绘图。提供 vbs/njs 两个脚本引擎共享同一 stdlib，无需建项目即可运行脚本，也以 NuGet 包形式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯托管 decoder-only LLM 引擎：MoE、KV cache、RoPE、schema 约束函数调用
- CUDA（NVRTC/IL→CUDA）与 DirectML 两种 GPU 后端，ONNX 模型导入导出与 CPU/GPU 前向评估
- NumericTable 统一表格数据模型，ML 步骤间无需转换代码即可链式调用
- vbs/njs 双脚本引擎共享 stdio/stdlib 标准库，脚本直接运行

## 适用场景

- 用 VB 或 JS 脚本写可复现的数据分析与统计流程
- 在 .NET 环境下运行本地 LLM 推理与 agent 循环
- 生成出版质量的 2D/3D 图表与 SVG/d3js 导出
- 基于 CUDA/DirectML 做 GPU 异构计算与深度学习训练

## 场景标签

`数据分析` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L8: > A VisualBasic(.NET) language kernel and runtime for scientific data computing, deep learning, LLM inference, GPU a
> L26: |**LLM engine**|`llm/`|A pure-managed **decoder-only LLM** implementation: MoE, KV cache, RoPE, function calling wi
> L25: |**Math & data science**|`Data_science/`|Numerical math, statistics, ODE solvers, **deep learning (CNN / RNN / Tran

## 星数曲线

```mermaid
xychart-beta
    title "xieguigang/sciBASIC 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 78 --> 81
    line [79, 80, 79, 80, 80]
```

2026-10-27 79 → 2026-11-29 80（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0096471ec04b` · [字段定义](../../DATASET.md)*
