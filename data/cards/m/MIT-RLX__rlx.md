# MIT-RLX/rlx

⭐ 55 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/MIT-RLX/rlx) · [官网](https://mit-rlx.github.io/rlx/) · 组织维护

**Rust 编写的 ML 编译器与运行时：一套 IR 多后端推理与训练**

以 Rust 实现的机器学习编译器与运行时：提供 JAX 形状的张量 IR（grad/jvp/hvp/vmap），经 HIR→MIR→LIR 融合与内存规划后，在各硬件后端以原生内核执行，未接线的算子走可移植回退并生成派发报告。支持反向/前向自动微分、多种优化器、量化感知训练与跨机数据/张量/专家并行。模型可从 PyTorch torch.export、ONNX、GGUF、safetensors 导入；定位为推理与边缘优先，非前沿规模预训练。安装走 crates.io 或 git 源码 cargo 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套 IR 覆盖 CPU/Apple/NVIDIA/AMD/Intel/TPU/浏览器/微控制器/FPGA 等后端
- 支持反向与前向自动微分、vmap、Adam 到 Muon/SOAP 的优化器
- 可导入 PyTorch(torch.export)/ONNX/GGUF/safetensors 权重
- 同一 API 生成 Python/JavaScript/Swift 等 20+ 语言绑定

## 适用场景

- 在多种硬件后端运行 transformer 与视觉模型的推理
- 用统一 IR 做训练与微调，包括分布式数据并行
- 把 PyTorch 模型导出为可部署的单一 .rlx 包或 WASM 浏览器形态

## 场景标签

`微调` `模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: **RLX is a machine-learning compiler and runtime for inference and training,
> L12: written in Rust.** A small, serializable tensor IR with JAX-shaped transforms
> L14: (HIR → MIR → LIR), then run through native kernels on CPUs, Apple Silicon,

## 星数曲线

```mermaid
xychart-beta
    title "MIT-RLX/rlx 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-12-26 54 → 2027-01-01 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2b5012a6c208` · [字段定义](../../DATASET.md)*
