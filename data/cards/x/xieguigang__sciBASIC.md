# xieguigang/sciBASIC

⭐ 80 · Visual Basic .NET · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/xieguigang/sciBASIC) · [官网](http://sciBASIC.NET/) · 个人维护

**面向科研数据计算的 VisualBasic(.NET) 语言内核与运行时**

用纯 VisualBasic.NET 编写的跨平台框架，包含 116 个库工程，覆盖数值数学、统计、深度学习（CNN/RNN/Transformer/GNN 等）、集成学习、机器视觉、物理仿真与可视化出版级绘图。通过内置 vbs/njs/lua 三个脚本引擎以脚本方式运行分析，无需建工程；模型可通过 PyTorch .pt、HuggingFace safetensors 与 ONNX 进出主流 ML 生态，LLM 引擎为纯托管 decoder-only 实现。以 NuGet 包分发，运行于 .NET net10.0 的 Windows/Linux/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯托管实现的 PyTorch 兼容 autograd/nn API 与 .pt 读写、HuggingFace safetensors 读取、无外部推理引擎的 ONNX 求值
- decoder-only LLM 引擎：MoE、KV cache、RoPE、schema 约束的 function calling
- vbs/njs/lua 三脚本引擎共享同一 stdlib，可直接驱动 .NET 数据科学库
- CUDA 驱动 API 互操作与 DirectML GPU 后端，CPU-only 环境亦可运行

## 适用场景

- 用 VB.NET/JS/Lua 脚本编写可复现的科研数据分析命令行程序
- 在无 Python 的 .NET 环境中读写 PyTorch/HuggingFace/ONNX 模型
- 生成出版质量的 2D/3D 图表与网络布局图形
- 在 Windows/Linux/macOS 上做 GPU 加速的数值与张量计算

## 场景标签

`数据分析` `推理引擎` `模型训练` · 领域:效率与自动化

## 证据(README 行号)

> L33: |**Math & data science**|`Data_science/`|Numerical math, statistics, ODE solvers, **deep learning (CNN / RNN / Tran
> L35: |**LLM engine**|`llm/`|A pure-managed **decoder-only LLM** implementation: MoE, KV cache, RoPE, function calling wi
> L78: - **LLM inference & training** — decoder-only Transformer with MoE experts, KV cache prefill +

## 星数曲线

```mermaid
xychart-beta
    title "xieguigang/sciBASIC 星数(近 2 点)"
    x-axis ["2026-11-18", "2026-12-17"]
    y-axis "stars" 79 --> 81
    line [80, 80]
```

2026-11-18 80 → 2026-12-17 80（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `77a7d8298555` · [字段定义](../../DATASET.md)*
