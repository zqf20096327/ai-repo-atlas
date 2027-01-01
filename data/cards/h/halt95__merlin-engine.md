# halt95/merlin-engine

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/halt95/merlin-engine) · [官网](https://huggingface.co/halt95) · 个人维护

**面向消费级 RTX GPU 的开源模型长上下文推理服务引擎**

基于 vLLM 的 fork，针对 NVIDIA Ampere 与 Ada 架构 GPU 调优，在 1-4 张 RTX 3090 上以 262K 至 1M 上下文服务十五个开源模型，统一暴露 OpenAI 兼容 API，支持视觉、推理与工具调用。机制上把嵌入表放入主机内存以扩大 KV cache、在 Ampere 上启用自研 FP8 内核、默认开启推测解码，并提供 KV RAM 缓存与 swarm 并发模式。一条 setup.sh 命令完成安装与启动，不做系统级安装；要求 Linux x86-64、R580+ 驱动、Python 3.13 with uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条命令在 1-4 张 RTX 3090 上以 262K-1M 上下文服务 15 个开源模型
- 嵌入表驻留主机内存，同显存下扩大 KV cache；Ampere 自研 FP8 KV 内核
- 默认推测解码（DFlash2/MTP/DFly2.1），KV RAM 缓存与 swarm 并发模式
- OpenAI 兼容 API，含视觉（可选 VISION=1）、推理与工具调用

## 适用场景

- 在多张消费级 RTX 3090 上本地部署长上下文开源模型
- 为 Agent 应用提供带工具调用与多轮缓存复用的本地 API
- 在 24GB 显存约束下运行 220B 级 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Merlin is a vLLM fork tuned for NVIDIA Ampere and Ada GPUs. It serves fifteen open
> L14: and tool calling. One install, one command, pre-tuned profiles for the GPUs it finds.
> L13: models at long context (262K, up to 1M) on one to four RTX 3090s, behind one OpenAI-compatible API with vision, rea

## 星数曲线

```mermaid
xychart-beta
    title "halt95/merlin-engine 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 74 --> 87
    line [75, 76, 77, 79, 80, 82, 86, 86]
```

2026-12-14 75 → 2027-01-01 86（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c259900ee948` · [字段定义](../../DATASET.md)*
