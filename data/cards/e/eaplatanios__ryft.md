# eaplatanios/ryft

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/eaplatanios/ryft) · [官网](https://platanios.ai/ryft/) · 个人维护

**Rust 数值计算与机器学习框架：追踪、自动微分与 JIT 编译**

类似 JAX 的 Rust 框架，将自动微分、批处理与即时编译组合应用于通用 Rust 函数：通过 trace 记录运算并经 XLA/StableHLO 编译为可在 CPU、GPU、TPU 等设备执行的程序，无需 Python 运行时。提供 safetensors 权重导入与检查点保存恢复、自定义 GPU 内核编写（cuTile/Mosaic/Triton），按 Rust feature flag 选择 CUDA/ROCm/TPU/Metal 等设备插件。首个构建会下载原生库，指定 Rust 工具链 1.100.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- trace 通用 Rust 函数并经 XLA 编译到 CPU/GPU/TPU，无需 Python 运行时
- 自动微分与 batch/jit 组合，编译产物可在同形状输入间复用
- safetensors 权重导入与检查点保存恢复，支持异步保存与分片变更
- #[kernel] 宏编写自定义 GPU 内核，支持 cuTile/Mosaic/Triton 编译器

## 适用场景

- 在 Rust 中构建机器学习训练流程并编译到 GPU/TPU 执行
- 对数值函数求梯度并对批量输入做编译执行
- 保存/恢复训练检查点并在不同设备间恢复数组
- 编写并验证自定义 GPU 内核

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: Ryft is a Rust framework for numerical computing and machine learning. Like [JAX][jax], it lets you compose automati
> L8: differentiation, batching, and just-in-time compilation. **You can trace a generic Rust function and compile it for 
> L120: - **`xla`** adds [`ryft::xla`][ryft-xla] for placement and compilation, [`ryft::mlir`][ryft-mlir] for building and

## 星数曲线

```mermaid
xychart-beta
    title "eaplatanios/ryft 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 18 --> 29
    line [19, 20, 22, 23, 25, 28]
```

2026-11-24 19 → 2026-12-23 28（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5d57691fe5a7` · [字段定义](../../DATASET.md)*
