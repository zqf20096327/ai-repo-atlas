# eaplatanios/ryft

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/eaplatanios/ryft) · [官网](https://platanios.ai/ryft/) · 个人维护

**Rust 数值计算与机器学习框架：追踪、自动微分与 JIT 编译**

Ryft 提供 Rust 生态的数值计算与机器学习框架，机制类似 JAX：对泛型 Rust 函数做追踪记录操作，支持自动微分、batching 与 JIT 编译，可将函数编译到 CPU/GPU/TPU 等设备且无需 Python 运行时。以多 crate 组织（core/macros/xla/mlir/pjrt/kernels/cuda/rocm 等），通过 cargo feature flags 选择功能：safetensors 检查点、JSONL/Parquet/Arrow 数据集、AdamW 等优化器、tokenizer 与对话渲染、S3/GCS 对象存储与 Hugging Face Hub 访问，支持 cuTile/Mosaic/Triton 编写自定义 GPU kernel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 追踪 Rust 函数并经 XLA/StableHLO 编译为可复用程序，同形状批次可复用编译产物
- 无需 Python 运行时，从 safetensors 导入预训练权重，含检查点恢复训练
- feature flags 覆盖 CUDA/ROCm/TPU/Neuron/Metal 设备与 cuTile、Mosaic、Triton kernel 编译器

## 适用场景

- 在 Rust 项目中训练和运行模型并保存/恢复检查点
- 将训练步骤编译到 GPU/TPU 并复用编译产物
- 用 Rust 编写并编译自定义 NVIDIA/AMD GPU kernel
- 从 Hugging Face Hub 加载模型与数据集做训练

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L14: Ryft is a Rust framework for numerical computing and machine learning. Like [JAX][jax], it lets you compose automat
> L138: - **`xla`** adds [`ryft::xla`][ryft-xla] for placement and compilation, [`ryft::mlir`][ryft-mlir] for building and
> L155: - **`cuda` and `rocm`** expose the GPU launchers through [`ryft::cuda`][ryft-cuda] and [`ryft::rocm`][ryft-rocm].

## 星数曲线

```mermaid
xychart-beta
    title "eaplatanios/ryft 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 18 --> 32
    line [19, 20, 22, 23, 25, 28, 30, 31, 31]
```

2026-12-03 19 → 2027-01-02 31（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `f26be6130de2` · [字段定义](../../DATASET.md)*
