# truespar/paddock

⭐ 179 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/truespar/paddock) · 组织维护

**面向 NVIDIA 与 Apple Silicon 的 Rust 原生开源模型推理服务器**

用 Rust 编写的模型推理服务器，含调度器、paged KV cache、CUDA/Metal 内核等自有引擎组件（自称非封装）。提供 paddock-runner（运行模型）与 paddock（管理器，捆绑内置 Studio Web UI）两个二进制；API 兼容 OpenAI 与 Anthropic 格式，支持 GGUF 与 safetensors 权重及多种量化格式。面向在 Blackwell 等 GPU 上生产环境运行开源模型的组织，macOS 原生应用为预发布状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI/Anthropic 兼容 API，含 embeddings、图像生成、语音转录、Realtime WebSocket
- GGUF + safetensors 权重，FP8/NVFP4/MXFP4/Q8/Q4 等 per-tensor 量化分发
- paged KV cache、continuous batching、radix prefix caching、KV offload 与 MoE 专家流式加载
- 内置 Studio Web UI：下载/管理/对比模型，含 Reads、Tables、Masks、Embeddings 页面

## 适用场景

- 在组织的 NVIDIA GPU 上以生产方式运行开源模型
- 为 coding agent 等长上下文、共享前缀的并发负载做推理服务
- 通过内置 Studio 下载、测试并与云端模型对比本地模型
- 在 Apple Silicon Mac 上通过 Metal 后端运行模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: AI inference server written in Rust, for NVIDIA GPUs and for Apple Silicon, with an OpenAI and
> L17: Two binaries, paddock-runner is what runs models and is really the only thing needed but we made
> L204: **Serving.** Paged KV cache, continuous batching with chunked prefill, radix

## 星数曲线

```mermaid
xychart-beta
    title "truespar/paddock 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 168 --> 180
    line [170, 169, 170, 172, 173, 174, 175, 176, 177, 178, 179, 179]
```

2026-11-25 170 → 2026-12-24 179（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `56597ccf118e` · [字段定义](../../DATASET.md)*
