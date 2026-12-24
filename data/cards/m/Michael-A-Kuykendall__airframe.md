# Michael-A-Kuykendall/airframe

⭐ 26 · Rust · MIT · 推送 2026-11-12 · [GitHub](https://github.com/Michael-A-Kuykendall/airframe) · [官网](https://crates.io/crates/airframe) · 个人维护

**面向 Rust 开发者的纯 Rust WebGPU GGUF 推理引擎**

以 Rust 库形式发布在 crates.io 的 GGUF 模型推理引擎，使用 wgpu 与 WGSL 实现稠密推理，可在 NVIDIA、AMD、Intel 与 Apple Silicon GPU 上运行。仅支持经校验的 Llama 与 Qwen3 稠密模型计划，缺少元数据或不支持的操作会显式拒绝；Gemma2、MoE、多模态等执行器未启用。提供 GGUF 解析、量化权重解码（Q4_0 至 Q6_K）、RoPE/注意力/FFN/采样等组件。作为 Shimmy 服务器引擎使用，运行服务器需参照 Shimmy。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现，基于 wgpu/WGSL，无 C++/Python/llama.cpp 依赖
- 支持 NVIDIA、AMD、Intel、Apple Silicon 多 GPU 后端
- 提供 GGUF 解析、量化权重解码与采样等推理组件
- 通过 crates.io 发布，cargo 依赖接入

## 适用场景

- 在 Rust 项目中直接加载 GGUF 模型做本地推理
- 作为 Shimmy 服务器的底层推理引擎
- 在多种 GPU（含 Apple Silicon）上运行 Llama/Qwen3 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  ### Airframe 0.4.6 — Rust/WGSL dense inference engine
> L12: Airframe is the engine behind Shimmy.
> L15: The runtime uses Rust, wgpu and WGSL. A backend API being portable does not mean

## 星数曲线

```mermaid
xychart-beta
    title "Michael-A-Kuykendall/airframe 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-24"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-25 25 → 2026-12-24 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f7adad91012b` · [字段定义](../../DATASET.md)*
