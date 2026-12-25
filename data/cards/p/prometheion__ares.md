# prometheion/ares

⭐ 7 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/prometheion/ares) · 个人维护

**面向消费级 GPU 的 GGUF 模型本地推理服务器**

用 Rust 编写的本地推理服务器，在一至数块消费级 GPU 上运行 GGUF 模型，兼容 OpenAI 与 Anthropic API。关键机制：专家混合模型按收益分布于 VRAM/RAM/SSD 的专家缓存、多请求并发各自独立上下文与提示缓存、多模型共享专家缓存。当前处于实验阶段、尚无发布版，需从源码用 cargo 构建，依赖 Linux、GPU 驱动与 Vulkan/CUDA 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 混合专家缓存将超过 VRAM 容量的模型分布于 VRAM、RAM 与 SSD
- 多请求并发，每个请求独立上下文并复用提示缓存
- 多模型同时加载并共享专家缓存
- 兼容 OpenAI 与 Anthropic API，服务监听 127.0.0.1:8000

## 适用场景

- 在消费级 GPU 上自托管运行 GGUF 格式的本地模型
- 为 Claude Code 等 agent 提供本地 API 后端
- 在有限显存内运行较大的混合专家模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Ares is a local inference server for GGUF models on one to a few consumer GPUs. It is compatible
> L6: with the OpenAI and Anthropic APIs, so agents such as Claude Code work with it.
> L17: > **Ares is experimental.** There is no release yet, and options, the API and the files it keeps

## 星数曲线

```mermaid
xychart-beta
    title "prometheion/ares 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-16 6 → 2026-12-25 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `be2ea19599cd` · [字段定义](../../DATASET.md)*
