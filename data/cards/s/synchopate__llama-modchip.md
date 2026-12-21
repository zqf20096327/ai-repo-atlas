# synchopate/llama-modchip

⭐ 1,497 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/synchopate/llama-modchip) · [官网](https://synchopate.github.io/) · 个人维护

**在 16-64GB 内存 CPU/混合设备上本地推理 3B-763B MoE 模型**

基于 ggml-org/llama.cpp 的一组 C/C++ 运行时优化与预编译可移植二进制，通过 0-GPU CPU-RAM MoE 缓存（--moe-cache-cpu-mib）、MaxQ 量化、多 ISA SIMD 与 Metal 内核、RouteCrack 2.0 投机解码和多节点 RAM 池化，在无 GPU 的标准机器上运行 3B 至 763B 参数的稀疏 MoE 模型，提供 CLI 与 OpenAI 兼容 SSE 网关。面向 16-64GB 内存的工程师、研究者与本地 AI 用户；README 明确说明不适合高并发多用户生产 API，且低比特量化存在可测的困惑度/KLD 损失，各发布附 SHA-256 校验、基准 JSON 日志与技术论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 <64 GiB RAM（0 GPU）运行 763.2B DeepSeek-V4.1 依赖 CPU-RAM/NVMe MoE 缓存（O_DIRECT、classlru）
- RouteCrack 2.0 投机解码与 SF1Bit 阶段-2 固定，附逐项基准与质量门数据
- 多 ISA（AVX2/AVX512/Metal）内核与预编译 Linux x86_64 二进制，SHA-256 校验发布
- ./modchip CLI 提供 setup/chat/bench/cluster 等子命令与 OpenAI 兼容 SSE 网关（:8787/:8789）

## 适用场景

- 在没有 GPU 的 16-64GB 笔记本、台式机或 Mac Studio 上单用户交互式运行开源 MoE 模型
- 用小型 LAN 集群做多节点 RAM 池化以承载超内存模型
- 对量化模型的 PPL/KLD/贪心一致性做可复现基准与质量评估

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: High-throughput CPU and hybrid inference for 3B to 763B Sparse Mixture-of-Experts models on standard 16 GB, 24 GB, 3
> L24: `llama-modchip` (`v4.2.0`, Apache 2.0) is a set of C/C++ runtime optimizations and prebuilt portable binaries layer
> L26: - **Who this is for:** Engineers, researchers, and local-AI users running 16 to 64 GB laptops, desktops, Mac Studio

## 星数曲线

```mermaid
xychart-beta
    title "synchopate/llama-modchip 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1390 --> 1506
    line [1399, 1403, 1407, 1413, 1419, 1426, 1434, 1440, 1447, 1455, 1457, 1459, 1464, 1469, 1472, 1475, 1478, 1481, 1484, 1488, 1489, 1492, 1493, 1497, 1497]
```

2026-11-22 1,399 → 2026-12-21 1,497（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `66413ae7a12f` · [字段定义](../../DATASET.md)*
