# hyperionaidev/smol-metal

⭐ 39 · Objective-C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hyperionaidev/smol-metal) · 个人维护

**在小内存 Apple Silicon Mac 本地运行大 MoE 模型的推理引擎**

基于 Metal、Objective-C++、ARM64 NEON 与 Accelerate/AMX 构建的 Apple Silicon 推理引擎，面向 8 GB 内存 Mac。核心机制是将冷 MoE 专家与大查找表从 NVMe 流式读取，活跃权重与 KV 缓存保留在统一内存中；配合 Aged-LFU 专家缓存、.q4pack 打包与自定义 Metal 内核。构建依赖 macOS（Apple Silicon M1–M4）、Xcode 命令行工具、CMake ≥ 3.20 及已构建的 llama.cpp。提供基准测试、OpenAI 兼容本地服务器与终端聊天客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冷专家与查找表从 NVMe 流式读取，活跃权重留在统一内存
- smol-server 提供本地 OpenAI 兼容服务器，附 TUI 聊天客户端
- smol-repack 将热点专家打包为 .q4pack sidecar 加速冷启动
- 结合 Metal GPU、ARM64 NEON、Apple AMX 与 E-cores 协同计算

## 适用场景

- 在 8 GB 内存的 MacBook 上本地运行 35B 级 MoE 模型
- 对 GGUF 模型做内存占用与解码/预填充基准测试
- 本地启动 OpenAI 兼容服务器并在终端与模型对话

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: `smol-metal` is a lightweight Apple Silicon inference engine built in Metal, Objective-C++, ARM64 NEON, and Accelera
> L17: Requires macOS on Apple Silicon (M1–M4), Xcode Command Line Tools, CMake ≥ 3.20, and a built `llama.cpp` checkout:

## 星数曲线

```mermaid
xychart-beta
    title "hyperionaidev/smol-metal 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-17", "2026-12-24"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 39]
```

2026-12-10 37 → 2026-12-24 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2c96db26bd74` · [字段定义](../../DATASET.md)*
