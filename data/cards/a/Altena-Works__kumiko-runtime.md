# Altena-Works/kumiko-runtime

⭐ 13 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Altena-Works/kumiko-runtime) · 个人维护

**单 GPU 运行 PCLQ 量化 LLM 检查点的推理运行时**

Kumiko Runtime（krt）是一个用 Rust/CUDA 实现的推理运行时，用于在单张 GPU 上执行 Polar-Coded Lattice Quantization（PCLQ, N=16,384）格式的模型检查点，配套发布 Hugging Face 上的 Muse-Glimmer-1.5-30B-PCLQ 模型。机制包括：启动时探测 GPU 架构并按 3 档 VRAM 策略放置权重与 KV、Paged KV（FP8/INT8/Q4_0）、可选 Noesis-Halo O(1) 内存模式、CUDA-Graph 推测解码（M=2..8）、AVX-512 VNNI 的 CPU 伴随路径；形式化方面附 18 个 Lean 4 定理证明。支持 sm_80/86/89/90a/120 五种架构的 fatbin，需从源码编译，CUDA 为必需依赖。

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

- 支持 5 种 GPU 架构（sm_80/86/89/90a/120）的单一 fatbin 与设备能力自动探测
- 默认 Full O(T) Paged KV，可选 Noesis-Halo v2/v3 O(1) 内存模式
- CUDA-Graph M=2..8 推测验证配 O(1) 增量 N-gram drafter
- 18 个 Lean 4 形式化定理（声明 0 sorry，仅标准公理）

## 适用场景

- 在 16 GB 消费级 GPU 上运行 PCLQ 量化的 30B 模型检查点
- 长上下文推理时按 VRAM 档位选择 KV 放置与页剪枝策略
- 复现 README 中带形式化证明的量化解码行为

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Cross-GPU, Hardware-Adaptive Single-GPU Inference Runtime for Polar-Coded Lattice Quantization (<code>N = 16,384</c
> L23: **Kumiko Runtime (`krt`) v4** executes **Polar-Coded Lattice Quantization (PCLQ, $N = 16{,}384$)** checkpoints on a
> L57: > **Figure 1 | Kumiko Runtime (`krt`) v2 end-to-end architecture and cross-GPU hardware mapping.** **(01)** `KrtDev

## 星数曲线

```mermaid
xychart-beta
    title "Altena-Works/kumiko-runtime 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2027-01-01 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `3b43f63121ad` · [字段定义](../../DATASET.md)*
