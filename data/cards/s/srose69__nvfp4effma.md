# srose69/nvfp4effma

⭐ 3 · Cuda · AGPL-3.0 · 推送 2026-11-16 · [GitHub](https://github.com/srose69/nvfp4effma) · 个人维护

**让无原生 FP4 的 NVIDIA GPU 运行 NVFP4 GEMM 与量化**

CUDA 计算库，在 sm_50–sm_90 的 NVIDIA GPU 上提供 NVFP4（E2M1）格式的 GEMM、GEMV、线性层与量化算子：权重保持 4.5 bit/值的 NVFP4，块内乘积精确、FP32 累积，输出 BF16/FP16/FP32；逐位读取与生成 ModelOpt、Transformer Engine、cuBLASLt 的全部 NVFP4 变体。提供 C API 与 PyTorch 绑定（torch.ops 算子、NVFP4Linear 等），sm_75–sm_89 走 INT8/BF16 tensor core 路径，含 MoE 分组 GEMM。作者在 GTX 1080 与 L40S 上实测，其他架构部分仅编译未测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- sm_50–sm_90 全覆盖的 NVFP4 GEMM/GEMV/量化 CUDA 内核，FP32 累积、位可复现
- 逐位兼容 ModelOpt / Transformer Engine / cuBLASLt 的全部 NVFP4 变体
- sm_75–sm_89 tensor-core 路径与 MoE 分组 GEMM
- C API 与 PyTorch 绑定，所有 Python 调用为带 Meta kernel 的 torch.ops 算子

## 适用场景

- 在 GTX 10 系列等旧 GPU 上以 4-bit 权重运行 LLM 推理
- 加载 ModelOpt / Transformer Engine 的 NVFP4 检查点做计算
- 为 MoE 层做分组 GEMM 的自定义推理引擎开发

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **NVFP4 GEMM, GEMV, linear layers and quantization for NVIDIA GPUs without native FP4**
> L13: Blackwell-class GPUs (sm_100+). **NVFP4EffMA** brings the same data format to the GPUs most people still
> L94: - **PyTorch bindings**: functional API (`quantize`, `quantize_int8`, `dequantize`, `linear` with

## 星数曲线

```mermaid
xychart-beta
    title "srose69/nvfp4effma 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5cd4ff59479c` · [字段定义](../../DATASET.md)*
