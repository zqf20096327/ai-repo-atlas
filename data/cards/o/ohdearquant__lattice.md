# ohdearquant/lattice

⭐ 47 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/ohdearquant/lattice) · [官网](https://khive.ai) · 个人维护

**为 Apple Silicon 用户提供本地运行的 Rust 推理引擎与 macOS 应用**

以纯 Rust 实现 transformer 模型的完整计算图（权重加载、分词、前向、量化、LoRA 训练），通过手写 Metal 着色器在 Apple Silicon 上加速推理，SIMD 内核覆盖 CPU 路径。仓库包含两部分：Rust 推理库工作区（嵌入、生成、量化、LoRA 微调、最优传输等 crate），以及 Lattice Studio——通过 CLI 子进程驱动引擎的 SwiftUI 原生 macOS 应用。支持 Qwen 系列生成模型与 10 个本地嵌入模型，提供 OpenAI 兼容 HTTP 服务。macOS 应用需按 INSTALL.md 指引构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现完整计算图，无 ONNX/Python/CUDA 依赖
- Metal GPU 后端加速 Apple Silicon 推理，WGPU 作为跨平台回退
- 支持 Q8/Q4/QuaRot 量化与 Q4+LoRA 推理
- OpenAI 兼容 /v1/chat/completions HTTP 服务

## 适用场景

- 在 Apple Silicon 上本地运行生成与嵌入模型
- 将 Rust 嵌入服务作为库依赖接入应用
- 通过量化与 LoRA 微调定制本地模型
- 在 macOS 图形界面管理本地模型库与多轮对话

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
    x-axis ["2026-11-21", "2026-12-06", "2026-12-20"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-11-21 46 → 2026-12-20 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ed7a235267f8` · [字段定义](../../DATASET.md)*
