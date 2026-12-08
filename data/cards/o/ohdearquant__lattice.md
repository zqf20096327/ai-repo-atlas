# ohdearquant/lattice

⭐ 47 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/ohdearquant/lattice) · [官网](https://khive.ai) · 个人维护

**面向 Apple Silicon 的纯 Rust 本地 Transformer 推理引擎与 macOS 应用**

仓库包含两部分：一个由多个 crate 组成的 Rust 推理工作区，覆盖嵌入、文本生成、量化（Q8/Q4/QuaRot）、LoRA 微调与最优传输，不依赖 ONNX、Python 或 CUDA，计算图全部以 Rust 实现；以及 Lattice Studio——一个通过 CLI 子进程驱动该引擎的 SwiftUI 原生 macOS 应用，提供 LoRA 训练损失曲线、量化前后对比、多轮对话与模型库管理。提供 cargo install 安装、OpenAI 兼容 HTTP 服务与交互式 CLI。基准数据以单机快照为主，部分跨引擎对比表已声明撤回。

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

- 纯 Rust 实现完整计算图：权重加载、分词、前向、量化与 LoRA 训练，无 Python/ONNX/CUDA
- Metal 手写着色器加速 Apple Silicon，SIMD 内核（AVX2/NEON）覆盖 CPU 路径
- OpenAI 兼容 /v1/chat/completions HTTP 服务与交互式聊天 CLI
- 10 个本地嵌入模型与 QuaRot 旋转式 4-bit 量化、Q4+LoRA 推理

## 适用场景

- 在 Apple Silicon 上本地运行 Qwen 系列生成与嵌入模型
- 通过 OpenAI 兼容 API 把本地模型接入现有应用
- 对模型做 Q4 量化并用 LoRA 适配器进行推理
- 在 macOS 原生应用中训练和对比 LoRA 适配器

## 场景标签

`推理引擎` `模型量化` `微调` · 领域:训练与推理

## 证据(README 行号)

> L24: **A Rust inference library.** A workspace of focused crates covering embeddings,
> L28: OpenAI-compatible HTTP server.
> L154: |`lattice-serve`|HTTP server and the `lattice` CLI: OpenAI-compatible routes, model workers, LoRA serving; install

## 星数曲线

```mermaid
xychart-beta
    title "ohdearquant/lattice 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-06", "2026-12-08"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-11-08 46 → 2026-12-08 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `d7fde9dacf66` · [字段定义](../../DATASET.md)*
