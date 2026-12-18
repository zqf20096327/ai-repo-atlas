# synchopate/llama-modchip

⭐ 1,493 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/synchopate/llama-modchip) · [官网](https://synchopate.github.io/) · 个人维护

**在无 GPU 的 CPU/混合设备上运行 26B-763B MoE 模型的推理运行时**

基于 llama.cpp 的 C/C++ 运行时优化与预编译二进制集合，通过 CPU-RAM MoE 缓存（--moe-cache-cpu-mib）、MaxQ 量化、多 ISA SIMD 与 Metal 内核、RouteCrack 2.0 投机解码及多节点 RAM 池化，在 16-64 GB 内存的普通机器上运行 3B-763B 开源 MoE 模型，并提供 CLI 与 OpenAI 兼容 SSE 网关。面向工程师、科研人员与本地 AI 用户；不面向高并发多用户生产 API。每个版本发布 SHA-256 校验二进制、基准 JSON 日志与技术论文 PDF，并明示量化带来的困惑度/KL 误差权衡。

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

- 0-GPU CPU-RAM MoE 缓存支持在 <64 GiB RAM 运行 763.2B 模型（NVMe 缓存需 1-2 轮预热）
- RouteCrack 2.0 投机解码与 SF1Bit Stage-2 pinning 集成于统一补丁
- 发布可复现 SHA-256 校验二进制、原始基准 JSON 日志与技术论文 PDF
- 支持多节点 RPC 集群 RAM 池化与 AMD Zen 5/Apple Silicon SIMD/Metal 内核

## 适用场景

- 在没有 GPU 的笔记本/桌面/Mac Studio 上以交互速度运行 30B-763B 开源 MoE 模型
- 单用户本地聊天或浏览器 HUD 使用（终端 chat 或 :8787 web 界面）
- 小型 LAN 集群通过多节点 RAM 池化运行超大模型
- 需要带质量指标（PPL/KLD）的 CPU 推理基准与评测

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
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1343 --> 1505
    line [1356, 1380, 1389, 1399, 1403, 1407, 1413, 1419, 1426, 1434, 1440, 1447, 1455, 1457, 1459, 1464, 1469, 1472, 1475, 1478, 1481, 1484, 1488, 1489, 1492]
```

2026-11-19 1,356 → 2026-12-18 1,492（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ea66c87b555a` · [字段定义](../../DATASET.md)*
