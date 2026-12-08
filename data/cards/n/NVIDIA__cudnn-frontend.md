# NVIDIA/cudnn-frontend

⭐ 1,026 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/NVIDIA/cudnn-frontend) · [官网](https://docs.nvidia.com/deeplearning/cudnn/latest/) · 组织维护

**面向 GPU 开发者的 cuDNN 图 API 与开源核接入库**

cuDNN 库的开源前端入口，提供 header-only C++ API 与 Python 接口（nanobind 绑定、原生 PyTorch 集成），面向 Hopper 与 Blackwell 架构 GPU，支持 FP16/BF16/FP8/MXFP8 精度。核心机制是统一 Graph API 描述子图并内置自动调优；同时发布一批开源 CuTe DSL 核（SDPA/Flash Attention、MoE 分组 GEMM 融合、RMSNorm+SiLU、稀疏注意力等），可通过环境变量启用或选择执行计划。安装依赖 cuDNN≥8.5、CUDA Toolkit 与 NVIDIA 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- header-only C++ API 与 Python 接口（含 PyTorch 集成与 torch.compile 兼容包装器）
- 统一 Graph API 描述子图，内置自动调优与计划选择
- 开源 CuTe DSL 核：SDPA/Flash Attention、分组 GEMM+SwiGLU、Flex Attention、NSA 等
- 支持 Hopper/Blackwell GPU 上的 FP8/MXFP8 精度

## 适用场景

- 给大模型训练/推理管线接入 cuDNN attention 与 MoE GEMM 核
- 在 PyTorch 中通过自定义算子调用 cuDNN 融合核
- 检查、修改并贡献开源 GPU 核实现

## 场景标签

 · 领域:GPU 计算库/深度学习基础设施

## 证据(README 行号)

> L9: **cuDNN Frontend** is NVIDIA's modern, open-source entry point to the cuDNN library and a growing collection of high
> L11: It provides a **header-only C++ API** and a **Python interface** (with native PyTorch integration) to the cuDNN Gra
> L102: pip install nvidia-cudnn-frontend

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cudnn-frontend 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 991 --> 1029
    line [994, 996, 997, 999, 1000, 1002, 1005, 1007, 1008, 1007, 1008, 1009, 1011, 1014, 1016, 1017, 1021, 1023, 1025, 1026, 1026]
```

2026-11-08 994 → 2026-12-08 1,026（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `2b7293a77834` · [字段定义](../../DATASET.md)*
