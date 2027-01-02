# Trecto34/PreonStar

⭐ 26 · C++ · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Trecto34/PreonStar) · [官网](https://huggingface.co/Trecto) · 个人维护

**面向 AMD BC-250 的 C+Vulkan 本地 LLM 推理引擎**

以 C99 与 GNU make 构建的 Linux 推理引擎，主目标为 AMD BC-250，通过 Vulkan 运行 35B 级 MoE 模型，将其装入 10–16 GB 内存；权重超限时可从 SSD 流式读取专家，或跨两机分片。自研 BCQ 混合编码量化格式，支持 SealKV KV 压缩与 MFlashKV NVMe 分页至 1M 上下文。提供 CLI、HTTP 服务器、agent、基准与评测工具；CUDA 仅作分布式推理的次级后端，不支持 Windows/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BCQ 原生量化格式与非对称 GGUF 量化，35B MoE 装入 10–16 GB 内存
- SealKV 2–4 bit KV 压缩与 MFlashKV NVMe 分页，上下文最高 1M token
- 支持 Qwen4-35B-A3B、Qwen3.6/3.8、Inkling-2、Muse-Glimmer 等模型家族
- 提供 llama.cpp 兼容包装器（make llama-compat）以对接 llama.cpp UI

## 适用场景

- 在 AMD BC-250 单板上本地运行 35B MoE 模型
- 两台机器分担模型层做分布式推理
- 在 16 GB 内存内跑 128K–1M 长上下文

## 场景标签

`推理引擎` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: PreonStar is a plain C99 inference engine for 35B-parameter MoE and looped models on Linux. Its main target is the 
> L21: - **10 to 16 GB memory fit**: Runs 35B MoE models (~3B active parameters per token) with native **BCQ** and asymmet
> L22: - **BC-250 first**: Tuned AMD BC-250 Vulkan kernels are the main runtime. Generic Vulkan uses `VK_KHR_cooperative_m

## 星数曲线

```mermaid
xychart-beta
    title "Trecto34/PreonStar 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2027-01-01 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `704acb9eb218` · [字段定义](../../DATASET.md)*
