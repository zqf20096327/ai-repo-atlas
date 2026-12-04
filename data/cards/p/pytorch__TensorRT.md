# pytorch/TensorRT

⭐ 3,025 · Python · BSD-3-Clause · 推送 2026-12-03 · [GitHub](https://github.com/pytorch/TensorRT) · [官网](https://pytorch.org/TensorRT) · 组织维护

**将 PyTorch 模型编译到 NVIDIA TensorRT 的推理加速工具**

Torch-TensorRT 把 TensorRT 引入 PyTorch 工作流：通过 torch.compile 一行代码加速推理，或用 export 工作流先行优化并序列化模块，再部署到 PyTorch 或 C++/libtorch 环境（去除 Python 依赖）。通过 PyPI 与 PyTorch nightly 索引发布 wheel，也随 NVIDIA NGC PyTorch 容器分发。平台覆盖 Linux x86-64/SBSA GPU、Windows（仅 Dynamo）、Jetson（JetPack-4.4+ 需源码编译）。维护方提供 6 个月的弃用迁移期政策。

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

- 一行 torch.compile 调用即可启用 TensorRT 加速推理
- export 工作流支持 AOT 序列化并部署到 C++/libtorch
- 支持 FP8 与扩散模型、Hugging Face LLM 的优化文档路径
- Linux、Windows、Jetson（含 DLA）多平台 wheel 与 NGC 容器分发

## 适用场景

- 为 NVIDIA GPU 上的 PyTorch 模型降低推理延迟
- 在 C++ 服务中部署去除 Python 依赖的优化模型
- 在 Jetson 边缘设备上编译运行加速模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Torch-TensorRT brings the power of TensorRT to PyTorch. Accelerate inference latency by up to 5x compared to eager 
> L32: ### Option 1: torch.compile
> L43: If you want to optimize your model ahead-of-time and/or deploy in a C++ environment, Torch-TensorRT provides an exp

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/TensorRT 星数(近 14 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04"]
    y-axis "stars" 3016 --> 3026
    line [3019, 3017, 3021, 3022, 3023, 3022, 3020, 3019, 3018, 3020, 3022, 3023, 3025, 3025]
```

2026-11-01 3,019 → 2026-12-04 3,025（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `27f9d5304ae8` · [字段定义](../../DATASET.md)*
