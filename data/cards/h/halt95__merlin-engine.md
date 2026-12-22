# halt95/merlin-engine

⭐ 80 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/halt95/merlin-engine) · [官网](https://huggingface.co/halt95) · 个人维护

**在消费级 Ampere/Ada GPU 上以原生上下文窗口服务开源模型的推理引擎**

面向在 NVIDIA RTX 3090 等消费级显卡上部署开源大模型的人群：基于 vLLM 之上提供自有的量化配方与检查点、DFlash2/MTP 投机解码、主机内存中的 KV 缓存、按 GPU 布局给出实测配置的启动器。多个模型经由单一 OpenAI 兼容 API 提供服务，支持视觉、推理与工具调用。限制：仅支持 Linux x86-64、需 R580 以上驱动，硬件组合以 RTX 3090 多卡测试为主。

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

- 单条 OpenAI 兼容 API 服务多个开源模型，含视觉、推理与工具调用
- 嵌入表存放于主机内存，同显存下扩大 KV 缓存与上下文长度
- 默认开启投机解码（Qwen4 系 DFlash2，Flash-Next/27B 系 MTP）
- 启动器按 GPU 数量给出实测配置，./setup.sh 一条命令安装并启动

## 适用场景

- 在多张 RTX 3090 上本地部署开源模型并长上下文推理
- 为本地 agent 应用提供 OpenAI 兼容的推理后端
- 按已有 GPU 数量选择合适的模型与并行布局

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: Merlin is a serving engine for open models on NVIDIA Ampere and Ada GPUs, at native context windows with large KV p
> L14: OpenAI-compatible API, with vision, reasoning and tool calling. It is built on vLLM,

## 星数曲线

```mermaid
xychart-beta
    title "halt95/merlin-engine 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 74 --> 81
    line [75, 76, 77, 79, 80]
```

2026-12-14 75 → 2026-12-22 80（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a586a34c2a14` · [字段定义](../../DATASET.md)*
