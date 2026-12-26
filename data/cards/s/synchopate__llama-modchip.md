# synchopate/llama-modchip

⭐ 1,502 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/synchopate/llama-modchip) · [官网](https://synchopate.github.io/) · 组织维护

**在无 GPU 的 CPU/混合设备上运行 3B-763B MoE 大模型**

基于 llama.cpp 的 C/C++ 运行时优化与预编译二进制集合：提供 CPU-RAM MoE 缓存、MaxQ 量化、多 ISA SIMD/Metal 内核、RouteCrack 2.0 投机解码与多节点内存池化，统一封装为一个 CLI 与 OpenAI 兼容 SSE 网关。面向使用 16-64 GB 内存的笔记本、台式机、Mac Studio 或小型局域网集群的工程师与研究者，运行单用户交互式推理；明确不面向高并发多用户生产 API 场景，且量化带来可测的困惑度与 KL 散度损失。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需 GPU，在 16-64 GB 内存的机器上运行 3B-763B MoE 模型
- 通过 --moe-cache-cpu-mib 在 <64 GiB RAM 中运行 763.2B DeepSeek-V4.1（磁盘 213.45 GiB）
- 提供 OpenAI 兼容 SSE 网关、终端聊天与浏览器 HUD（端口 8787/8789）
- 每个版本发布 SHA-256 校验的二进制、原始 JSON 基准日志与技术论文 PDF

## 适用场景

- 在没有数据级 GPU 的工作站上以交互速度运行开源 MoE 大模型
- 用小型局域网节点做多机内存池化推理
- 查看附带的困惑度/KLD/SHA-256 一致性质量指标做量化评估

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: High-throughput CPU and hybrid inference for 3B to 763B Sparse Mixture-of-Experts models on standard 16 GB, 24 GB, 3
> L24: `llama-modchip` (`v4.2.0`, Apache 2.0) is a set of C/C++ runtime optimizations and prebuilt portable binaries layer
> L26: - **Who this is for:** Engineers, researchers, and local-AI users running 16 to 64 GB laptops, desktops, Mac Studio

## 星数曲线

```mermaid
xychart-beta
    title "synchopate/llama-modchip 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1411 --> 1510
    line [1419, 1426, 1434, 1440, 1447, 1455, 1457, 1459, 1464, 1469, 1472, 1475, 1478, 1481, 1484, 1488, 1489, 1492, 1493, 1497, 1498, 1499, 1502, 1502]
```

2026-11-27 1,419 → 2026-12-26 1,502（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `46564d710236` · [字段定义](../../DATASET.md)*
