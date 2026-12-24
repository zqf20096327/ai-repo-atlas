# halt95/merlin-engine

⭐ 80 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/halt95/merlin-engine) · [官网](https://huggingface.co/halt95) · 个人维护

**在消费级 RTX 3090 上以原生上下文服务开源模型的 vLLM 分支引擎**

基于 vLLM 的分支推理引擎，面向 NVIDIA Ampere 与 Ada 架构 GPU，在同一 OpenAI 兼容 API 后服务 13 个开源模型（视觉、推理、工具调用），单机 1-4 张 RTX 3090 运行 262K 至 1M 上下文。通过嵌入表驻留主机内存、Ampere FP8 KV cache 自研内核、投机解码（DFlash2/MTP）等机制扩展 KV 池；setup.sh 检测 GPU 后给出预调优配置，仅 Linux x86-64、需 Python 3.13 与 GCC，采用 Apache-2.0 许可。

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

- OpenAI 兼容 API 同时服务 13 个模型，含视觉、推理与工具调用
- 1-4 张 RTX 3090 运行 262K 至 1M 上下文，embedding 表驻留主机内存扩大 KV 池
- Ampere 上 FP8 KV cache 自研内核；默认开启 DFlash2/MTP 投机解码
- setup.sh 自动检测 GPU 并套用预调优配置，merlin doctor 检查系统

## 适用场景

- 在消费级 RTX 3090 多卡上本地部署长上下文开源模型
- 为需要视觉与工具调用的 agent 应用提供 OpenAI 兼容 API
- 本地多会话高并发推理（KV RAM cache 与 Swarm 模式）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Merlin is a vLLM fork tuned for NVIDIA Ampere and Ada GPUs. It serves thirteen open
> L13: models at long context (262K, up to 1M) on one to four RTX 3090s, behind one OpenAI-compatible API with vision, rea
> L158: Built on vLLM and the open-source work listed in CREDITS.md.

## 星数曲线

```mermaid
xychart-beta
    title "halt95/merlin-engine 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 74 --> 81
    line [75, 76, 77, 79, 80, 80]
```

2026-12-14 75 → 2026-12-24 80（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c90fb9a1adc8` · [字段定义](../../DATASET.md)*
