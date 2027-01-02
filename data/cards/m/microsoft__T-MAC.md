# microsoft/T-MAC

⭐ 1,018 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/microsoft/T-MAC) · 组织维护

**CPU/NPU 上的低比特 LLM 推理加速内核库，用查表替代反量化**

T-MAC 是微软发布的矩阵乘法内核库，通过查找表直接支持 int1/2/3/4 与 int8/fp16/fp32 的混合精度乘法，无需反量化，目标是加速 CPU 上的低比特 LLM 推理。支持 GPTQ/gguf 的 W4A16、BitDistiller/EfficientQAT 的 W2A16、BitNet 的 W1(.58)A8 模型，运行于 OSX/Linux/Windows 的 ARM/Intel CPU。GEMM 内核已集成进 llama.cpp 以加速 prefill。从源码构建，依赖 TVM 并需下载 clang+llvm，README 提示无法保证所有老代 x86 平台的加速效果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 查表（LUT）实现 int1/2/3/4 × int8/fp16/fp32 混合精度矩阵乘，无需反量化
- 支持 GPTQ/gguf、BitDistiller、EfficientQAT、BitNet 等格式与模型
- GEMM (N>1) 内核已集成到 llama.cpp 加速 prefill
- GPTQ 格式可支持（几乎）任意架构的 1/2/4-bit 量化模型

## 适用场景

- 在树莓派等低算力边缘设备上本地运行低比特量化 LLM
- 在 ARM/Intel CPU 上部署 BitNet、Qwen2、Llama 等量化模型
- 在功耗受限场景下降低 LLM 推理的能耗

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L25: T-MAC is a kernel library to directly support mixed-precision matrix multiplication (int1/2/3/4 x int8/fp16/fp32) w
> L116: ## Installation
> L166: > **Note**: We have noticed many users attempting to evaluate T-MAC on old-gen x86 platforms. However, x86 CPUs va

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/T-MAC 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1011 --> 1019
    line [1012, 1013, 1014, 1015, 1016, 1018, 1018]
```

2026-12-05 1,012 → 2027-01-02 1,018（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5dcd82bf5746` · [字段定义](../../DATASET.md)*
