# pytorch/TensorRT

⭐ 3,026 · Python · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/pytorch/TensorRT) · [官网](https://pytorch.org/TensorRT) · 组织维护

**将 PyTorch 模型编译为 TensorRT 以加速 NVIDIA GPU 推理**

Torch-TensorRT 是 PyTorch 的编译器扩展，把 PyTorch/TorchScript/FX 模型编译为 NVIDIA TensorRT 格式以降低推理延迟。提供两种工作流：torch.compile 一行代码加速，以及 export 式预先优化并序列化模块，可在 PyTorch 或 libtorch C++ 环境部署（无 Python 依赖）。通过 PyPI 与 PyTorch nightly 索引分发，也包含在 NVIDIA NGC PyTorch 容器中；Jetson 平台需源码编译（JetPack-4.4+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行 torch.compile 代码接入 TensorRT 加速推理
- export 工作流支持序列化后在 C++/libtorch 部署
- 提供 FP8 运行路径与 graph break 解析工具（文档资源）
- Linux x86-64/SBSA、Windows（Dynamo only）、Jetson 平台支持

## 适用场景

- 将 PyTorch 模型部署到 NVIDIA GPU 并降低推理延迟
- 在无 Python 依赖的 C++ 环境部署优化后的模型
- 在 Jetson 边缘设备上编译运行 PyTorch 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Torch-TensorRT brings the power of TensorRT to PyTorch. Accelerate inference latency by up to 5x compared to eager 
> L32: ### Option 1: torch.compile
> L43: If you want to optimize your model ahead-of-time and/or deploy in a C++ environment, Torch-TensorRT provides an exp

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/TensorRT 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3019 --> 3028
    line [3020, 3022, 3023, 3025, 3026, 3027, 3026, 3025, 3026, 3026]
```

2026-11-25 3,020 → 2026-12-24 3,026（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b1f3c2f47fd0` · [字段定义](../../DATASET.md)*
