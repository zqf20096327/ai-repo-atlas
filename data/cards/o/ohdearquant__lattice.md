# ohdearquant/lattice

⭐ 47 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ohdearquant/lattice) · [官网](https://khive.ai) · 个人维护

**为 Apple Silicon 用户提供本地 Rust 推理引擎与 macOS 模型工具**

纯 Rust 实现的 transformer 推理引擎，覆盖权重加载、分词、前向计算、量化（Q8/Q4/QuaRot）与 LoRA 训练，不依赖 ONNX、Python、CUDA 或外部 ML 运行时；通过手写 Metal shader 在 Apple Silicon 上加速，CPU 路径使用 AVX2/NEON SIMD 内核。提供两条使用路径：Rust crate 工作区（lattice-embed 等约 15 个 crate，可作库依赖）与 lattice CLI/HTTP 服务（OpenAI 兼容 /v1/chat/completions）；另附 SwiftUI 编写的 macOS 原生应用 Lattice Studio，经 CLI 子进程驱动引擎。支持约 10 个本地 embedding 模型与 Qwen 系列生成模型，权重从 HuggingFace 下载并本地缓存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 计算图：SIMD 内核与 Metal MSL shader，无 ONNX/Python/CUDA 依赖
- OpenAI 兼容 HTTP 服务（lattice serve）与交互式 chat CLI
- QuaRot 旋转式 4-bit 量化与 Q4+LoRA 推理
- 内置知识蒸馏管线与 Sinkhorn-Knopp 最优传输求解器

## 适用场景

- 在 Mac 上本地运行文本生成与 embedding 模型
- 用 Rust 库方式为应用嵌入本地向量生成能力
- 对模型做 Q8/Q4/QuaRot 量化与 LoRA 微调
- 通过 OpenAI 兼容接口对外提供本地模型服务

## 场景标签

`推理引擎` `模型量化` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3: Pure Rust inference engine for transformer models on Apple Silicon, with a
> L14: No ONNX. No Python. No CUDA. No external ML runtime. Lattice implements the full
> L28: OpenAI-compatible HTTP server.

## 星数曲线

```mermaid
xychart-beta
    title "ohdearquant/lattice 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-06", "2026-12-22"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-11-23 46 → 2026-12-22 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `851facea3d0c` · [字段定义](../../DATASET.md)*
