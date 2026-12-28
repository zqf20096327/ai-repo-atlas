# eaplatanios/ryft

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/eaplatanios/ryft) · [官网](https://platanios.ai/ryft/) · 个人维护

**Rust 数值计算与机器学习框架：追踪、自动微分与 JIT 编译**

受 JAX 启发的 Rust 框架，提供数组运算、函数追踪、自动微分、批处理与 JIT 编译；可追踪通用 Rust 函数并编译到 CPU/GPU/TPU，无需 Python 运行时。通过 cargo crate 组织为核心、优化器、数据集、检查点、XLA/MLIR/PJRT 编译后端与 GPU 内核等多个 crate，以 feature flags 控制启用项，默认启用 xla。支持 safetensors 权重导入、训练检查点恢复，以及从 JSON Lines/Parquet/Arrow 加载训练数据。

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

- 追踪 Rust 函数并经 XLA 编译到 CPU/GPU/TPU，无需 Python 运行时
- 自动微分支持按字段读取梯度（gradients.weight/bias）
- feature flags 控制可选能力：checkpoints、datasets、optimizers、cuda/rocm/tpu 等
- 支持通过 #[kernel] 用 Rust 编写自定义 GPU 内核（cuTile/Mosaic/Triton）

## 适用场景

- 在 Rust 中构建并训练/运行机器学习模型
- 将计算图编译复用到 GPU/TPU 等加速器
- 从 Hugging Face 导入预训练权重并续训

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L14: Ryft is a Rust framework for numerical computing and machine learning. Like [JAX][jax], it lets you compose automat
> L29: Run `cargo add ryft` in a Rust project, put the following in `src/main.rs`, and run `cargo run`. The default `xla`
> L130: The [`ryft` crate][lib] always exposes `ryft::core`, `ryft::macros`, and `ryft::kernels`. It also re-exports the c

## 星数曲线

```mermaid
xychart-beta
    title "eaplatanios/ryft 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 18 --> 32
    line [19, 20, 22, 23, 25, 28, 30, 31]
```

2026-11-29 19 → 2026-12-28 31（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `90422f4bc75c` · [字段定义](../../DATASET.md)*
