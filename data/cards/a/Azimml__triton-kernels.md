# Azimml/triton-kernels

⭐ 13 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Azimml/triton-kernels) · 个人维护

**为 LLM 推理提供 OpenAI Triton 编写的 GPU 算子库**

用 OpenAI Triton 编写的 LLM 推理 GPU 算子库，实现 RMSNorm、SwiGLU、W8A16/W4A16 量化 GEMM 与融合 MoE dispatch；每个算子附 PyTorch 参考实现、正确性测试与 roofline 分析，跨 NVIDIA/AMD 平台且无厂商专有 CUDA/HIP 代码。通过 git clone 后 pip install 安装，提供 PyTorch 风格的即插即用模块（TritonRMSNorm、Int8Linear 等）与 CPU 可跑的参考示例。README 自述定位为教学用途而非生产推理，不含 attention 算子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 RMSNorm、SwiGLU、INT8/W4A16 GEMM 与融合 MoE dispatch 算子
- 每个算子配 PyTorch 参考实现、正确性测试与 roofline 分析
- 跨 NVIDIA/AMD（Triton 后端），无厂商专有 CUDA/HIP 代码
- 提供可替换 nn 模块的 drop-in 形式（TritonRMSNorm/Int8Linear 等）

## 适用场景

- 为 LLM 推理管线替换 RMSNorm/SwiGLU 等算子做实验
- 学习 Transformer 算子的 roofline 优化方法与量化实现
- 在 AMD ROCm 上验证 MoE dispatch / W4A16 的正确性

## 场景标签

`模型量化` `推理引擎` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L10: High-performance GPU kernels for LLM inference, written in OpenAI Triton.
> L111: git clone https://github.com/Azimml/triton-kernels.git
> L123: - NVIDIA GPU (compute capability 8.0+) or AMD GPU (MI250X/MI300X via ROCm)

## 星数曲线

```mermaid
xychart-beta
    title "Azimml/triton-kernels 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 10 --> 14
    line [11, 13, 13]
```

2026-12-04 11 → 2026-12-06 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8ffd741187e0` · [字段定义](../../DATASET.md)*
