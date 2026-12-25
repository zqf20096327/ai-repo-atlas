# halt95/merlin-engine

⭐ 80 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/halt95/merlin-engine) · [官网](https://huggingface.co/halt95) · 个人维护

**在消费级 Ampere/Ada GPU 上以长上下文服务开源模型的推理引擎**

基于 vLLM 的分支项目，面向 NVIDIA Ampere 与 Ada 架构 GPU，将 14 个开源模型（含多个 MoE 与稠密模型）以 262K 至 1M 上下文、单 OpenAI 兼容 API 的形式对外服务，支持视觉、推理与工具调用。安装脚本自动检测 GPU 并套用预调参数，默认启用投机解码（DFlash2/MTP/lookup），嵌入表驻留主机内存以扩大 KV 池，提供 Swarm 模式提升会话上限。要求 Linux x86-64、R580+ 驱动、Python 3.13（uv）与 GCC。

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

- 14 个开源模型经单一 OpenAI 兼容 API 服务，支持视觉/推理/工具调用
- 嵌入表驻留主机 RAM 以扩大 KV 池，最长 1M 上下文
- 默认启用投机解码（DFlash2、MTP、lookup drafting）
- 一键脚本检测 GPU 并匹配预调布局，`merlin serve <model>` 直接启动

## 适用场景

- 在 RTX 3090 多卡环境本地部署长上下文开源模型
- 为 agent 应用提供带工具调用与缓存的推理后端
- 用一张 RTX 3090 运行 27B 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Merlin is a vLLM fork tuned for NVIDIA Ampere and Ada GPUs. It serves fourteen open
> L108: - **One command:** `merlin serve <model>` picks the layout for your GPUs.
> L165: Built on vLLM and the open-source work listed in CREDITS.md.

## 星数曲线

```mermaid
xychart-beta
    title "halt95/merlin-engine 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 74 --> 81
    line [75, 76, 77, 79, 80, 80]
```

2026-12-14 75 → 2026-12-25 80（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0618e058e8ce` · [字段定义](../../DATASET.md)*
