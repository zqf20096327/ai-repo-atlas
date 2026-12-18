# hyperionaidev/smol-metal

⭐ 39 · Objective-C++ · MIT · 推送 2026-12-07 · [GitHub](https://github.com/hyperionaidev/smol-metal) · 个人维护

**在小内存 Apple Silicon Mac 上运行大 MoE 模型的推理引擎**

面向 Apple Silicon 的本地推理引擎，通过 Metal GPU 与 ARM64 NEON/SDOT、Apple AMX 的异构执行，配合 NVMe-to-GPU 专家流式加载（MTLIOCommandQueue）与 RAM+SSD 分层 ExpertCache，在 8 GB 统一内存起步的 Mac 上运行 MoE 语言模型；支持从 GGUF 自动检测架构的可插拔架构注册表、Q8_0 KV 缓存与懒加载 SSD 查找表。当前支持 Qwen4-35B-A3B 与 Inkling-2-Mini 两类模型，MIT 许可。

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

- NVMe→Metal 专家流式加载与 Aged-LFU RAM+SSD ExpertCache
- Metal GPU + NEON/SDOT P-core + Apple AMX 异构执行
- GGUF general.architecture 自动检测的可插拔架构注册表
- 20.5B Engram/PLE 查找表全驻留 SSD（0 MiB 内存占用）

## 适用场景

- 在 8 GB 内存的 M1 Mac 上本地运行 30B 级 MoE 模型
- 为 GGUF 格式 MoE 模型查看内存与 SSD 占用分解
- 在 Apple Silicon 上进行 CPU/GPU/AMX 混合推理实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Generalized Apple Silicon Metal + ARM64 NEON/SDOT + Apple AMX SSD-streaming MoE inference engine.**
> L5: `smol-metal` runs massive Mixture-of-Experts language models on constrained Apple Silicon Macs (starting at **8 GB u
> L37: Requires macOS on Apple Silicon (M1/M2/M3/M4), Xcode Command Line Tools, CMake ≥ 3.20, and a built `llama.cpp` chec

## 星数曲线

```mermaid
xychart-beta
    title "hyperionaidev/smol-metal 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 39]
```

2026-12-10 37 → 2026-12-18 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `e1f63ed2420a` · [字段定义](../../DATASET.md)*
