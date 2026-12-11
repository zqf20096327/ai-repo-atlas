# NVIDIA/cudnn-frontend

⭐ 1,028 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/NVIDIA/cudnn-frontend) · [官网](https://docs.nvidia.com/deeplearning/cudnn/latest/) · 组织维护

**NVIDIA cuDNN 库的 C++/Python 前端接口，供开发者在 Hopper/Blackwell GPU 上构建和运行深度学习算子子图**

cuDNN Frontend 提供头文件式 C++ API 与基于 nanobind 的 Python 接口（含 PyTorch 集成），对接 cuDNN Graph API，面向 Hopper（H100/H200）与 Blackwell（B200/GB200/GB300）GPU，覆盖 FP16/BF16/FP8/MXFP8 精度。提供统一 Graph API 描述可复用子图、内置自动调优，并开源一批 CuTe DSL 内核：SDPA/Flash Attention、MoE 分组 GEMM 融合、RMSNorm+SiLU 等。Python 侧经 pip 安装，需 Python 3.10+、CUDA Toolkit 与 cuDNN ≥8.5.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 头文件 C++ API 与 Python 绑定（nanobind）对接 cuDNN Graph API，支持 PyTorch 集成与 torch.compile 兼容 ops
- 面向 Hopper 与 Blackwell GPU，覆盖 FP16/BF16/FP8/MXFP8 精度
- 开源 CuTe DSL 内核：SDPA/Flash Attention、MoE 分组 GEMM 融合、RMSNorm+SiLU、Flex/NSA attention 等
- 内置自动调优与引擎排名，可通过环境变量选择 FROST 引擎或固定计划

## 适用场景

- 在 Hopper/Blackwell GPU 上以 cuDNN 后端运行 attention/GEMM 等融合算子
- 为 MoE 训练构建分组 GEMM 融合计算图
- 将 cuDNN 内核封装为 PyTorch 自定义算子配合 torch.compile

## 场景标签

 · 领域:深度学习基础设施/GPU 计算库

## 证据(README 行号)

> L9: **cuDNN Frontend** is NVIDIA's modern, open-source entry point to the cuDNN library and a growing collection of high
> L11: It provides a **header-only C++ API** and a **Python interface** (with native PyTorch integration) to the cuDNN Gra
> L91: * **Unified Graph API:** Create reusable, persistent `cudnn_frontend::graph::Graph` objects to describe complex sub
> L102: pip install nvidia-cudnn-frontend

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cudnn-frontend 星数(近 20 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 994 --> 1031
    line [997, 999, 1000, 1002, 1005, 1007, 1008, 1007, 1008, 1009, 1011, 1014, 1016, 1017, 1021, 1023, 1025, 1026, 1028, 1028]
```

2026-11-12 997 → 2026-12-11 1,028（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cba30a4127f0` · [字段定义](../../DATASET.md)*
