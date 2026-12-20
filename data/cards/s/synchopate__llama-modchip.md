# synchopate/llama-modchip

⭐ 1,497 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/synchopate/llama-modchip) · [官网](https://synchopate.github.io/) · 组织维护

**让 16-64GB CPU 机器运行 3B-763B MoE 模型的推理运行时**

基于 ggml-org/llama.cpp 的 C/C++ 运行时优化与预编译可移植二进制集合，通过 CPU-RAM MoE 缓存、MaxQ 量化、多 ISA SIMD/Metal 内核、RouteCrack 2.0 投机解码和多节点 RAM 池化，在无 GPU 的标准内存机器上运行 3B 至 763B 参数的稀疏 MoE 模型，并提供 OpenAI 兼容的 SSE 网关。每次发布附 SHA-256 校验二进制、基准 JSON 日志、技术论文与方法学文档。README 明确指出不适用于高并发多用户生产 API 及不接受量化误差的工作流，吞吐数据为单用户测量。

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

- 0-GPU CPU-RAM MoE 缓存（--moe-cache-cpu-mib）使 763.2B DeepSeek-V4.1 可在 <64 GiB RAM 运行
- RouteCrack 2.0 投机解码与 SF1Bit Stage-2 pinning 内置于统一补丁
- 基于 llama.cpp 的补丁与预编译 Linux x86_64 便携二进制，附 SHA-256 校验
- 多节点 RPC 集群 RAM 池化与 OpenAI 兼容 SSE 网关（:8787/:8789）

## 适用场景

- 在没有数据中心 GPU 的 16-64GB 笔记本/台式机/Mac Studio 上以交互速度运行开源 MoE 模型
- 用小规模 LAN 集群做多节点内存池化推理
- 对 MoE 模型做 CPU 基准测试与质量评估（bench/eval 命令）

## 场景标签

`推理引擎` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: High-throughput CPU and hybrid inference for 3B to 763B Sparse Mixture-of-Experts models on standard 16 GB, 24 GB, 3
> L24: `llama-modchip` (`v4.2.0`, Apache 2.0) is a set of C/C++ runtime optimizations and prebuilt portable binaries layer
> L26: - **Who this is for:** Engineers, researchers, and local-AI users running 16 to 64 GB laptops, desktops, Mac Studio

## 星数曲线

```mermaid
xychart-beta
    title "synchopate/llama-modchip 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1379 --> 1507
    line [1389, 1399, 1403, 1407, 1413, 1419, 1426, 1434, 1440, 1447, 1455, 1457, 1459, 1464, 1469, 1472, 1475, 1478, 1481, 1484, 1488, 1489, 1492, 1493, 1497]
```

2026-11-21 1,389 → 2026-12-20 1,497（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `438bb3a2697c` · [字段定义](../../DATASET.md)*
