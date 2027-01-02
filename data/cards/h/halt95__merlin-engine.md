# halt95/merlin-engine

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/halt95/merlin-engine) · [官网](https://huggingface.co/halt95) · 个人维护

**在 RTX 3090/4090 上以长上下文运行开源模型的 vLLM 分支**

基于 vLLM 的推理服务分支，针对 NVIDIA Ampere 与 Ada 架构 GPU 调优：在 1–4 张 RTX 3090 上以 262K（最高 1M 实验性）上下文服务十五个开源模型，统一暴露 OpenAI 兼容 API，支持视觉、推理与工具调用。机制上把嵌入表移到主机内存以扩大 KV cache、在 Ampere 上提供自研 FP8 KV cache 内核、默认开启推测解码（DFlash2/MTP/DFly），并提供 `merlin tune` 与聊天页面。限制：仅支持 Linux x86-64、NVIDIA R580+ 驱动、Python 3.13。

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

- 在 RTX 3090 上服务 15 个开源模型，上下文 262K 至 1M（实验性）
- 统一 OpenAI 兼容 API，全部模型支持视觉、推理与工具调用
- FP8 KV cache（Ampere 自研内核）与 KV RAM cache、Swarm 模式
- 一键 setup.sh 按检测到的 GPU 自动选择预调优配置

## 适用场景

- 在消费级 GPU 上本地部署长上下文大模型服务
- 为本地 agent 应用提供带工具调用与视觉的 OpenAI 兼容 API
- 多卡 RTX 3090 环境下跑大参数 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Merlin is a vLLM fork tuned for NVIDIA Ampere and Ada GPUs. It serves fifteen open
> L13: models at long context (262K, up to 1M) on one to four RTX 3090s, behind one OpenAI-compatible API with vision, rea
> L194: Built on vLLM and the open-source work listed in CREDITS.md.

## 星数曲线

```mermaid
xychart-beta
    title "halt95/merlin-engine 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 74 --> 87
    line [75, 76, 77, 79, 80, 82, 86, 86]
```

2026-12-14 75 → 2027-01-02 86（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `63502706ea5f` · [字段定义](../../DATASET.md)*
