# halt95/merlin-engine

⭐ 76 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/halt95/merlin-engine) · [官网](https://huggingface.co/halt95) · 个人维护

**面向消费级 RTX 3090 的长上下文开源模型推理引擎**

基于 vLLM 的分支，针对 NVIDIA Ampere 与 Ada 架构 GPU 调优，在 1-4 张 RTX 3090 上以 262K（最高 1M）上下文服务十个开源模型，统一暴露 OpenAI 兼容 API，支持视觉、推理与工具调用。机制上通过将嵌入表放至主机内存扩大 KV cache、在 Ampere 上以自研内核启用 FP8 KV cache、默认开启投机解码，并提供 KV RAM 缓存与 Swarm 模式。通过 git clone 与 setup.sh 一键安装，不写入系统目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- vLLM 分支，面向 Ampere/Ada 消费级 GPU 的预调优配置
- 嵌入表驻留主机内存以扩展 KV cache，支持最长 1M 上下文
- Ampere 上 FP8 KV cache（无原生 FP8 的卡用自研内核）
- 默认投机解码（DFlash2/MTP）与 KV RAM 缓存、Swarm 模式

## 适用场景

- 在多张 RTX 3090 上本地部署长上下文开源模型
- 为 Agent 应用提供带工具调用与视觉能力的 OpenAI 兼容 API
- 多路并发对话场景下复用 KV 缓存加速后续轮次

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Merlin is a vLLM fork tuned for NVIDIA Ampere and Ada GPUs. It serves ten open
> L14: and tool calling. One install, one command, pre-tuned profiles for the GPUs it finds.
> L86: - **One command:** `merlin serve <model>` picks the layout for your GPUs.

## 星数曲线

```mermaid
xychart-beta
    title "halt95/merlin-engine 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 74 --> 77
    line [75, 76, 76]
```

2026-12-14 75 → 2026-12-17 76（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b190b1d3465f` · [字段定义](../../DATASET.md)*
