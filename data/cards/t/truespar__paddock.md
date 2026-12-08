# truespar/paddock

⭐ 174 · Rust · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/truespar/paddock) · 组织维护

**面向 NVIDIA GPU 与 Apple Silicon 的原生 Rust 开放模型推理服务器**

以 Rust 编写的推理服务器，包含 paddock-runner（运行模型）与 paddock（管理器，内建 Studio 网页界面）两个二进制。引擎本身实现调度器、分页 KV cache、内存管理与 CUDA/Metal kernel，OpenAI 与 Anthropic 兼容 API。支持 GGUF 与 safetensors 权重，FP8/NVFP4/MXFP4/Q8_0/Q4 等量化。面向需要在生产环境运行开放模型的组织，目标硬件为 Blackwell 系列 GPU 及 Ampere（A6000），Apple Silicon 支持处于 pre-release，原生 App 尚未功能完备。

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

- 提供 OpenAI 与 Anthropic 兼容 API（chat/completions/Responses/embeddings/图像/转录/Realtime WebSocket）
- 支持 GGUF 与 safetensors，FP8/NVFP4/MXFP4/Q8_0/Q4_K 等量化，按张量分发
- 内建 Studio 网页 UI：下载/管理/运行模型、与 OpenRouter 等云端模型并排对比
- 面向 agentic 负载的 continuous batching、radix prefix caching 与 KV offload

## 适用场景

- 在组织内部署开放模型的推理服务
- 将本地模型与 OpenRouter 等云端模型同提示词并排对比测试
- 为多个 coding-agent 会话提供长上下文推理后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: AI inference server written in Rust, for NVIDIA GPUs and for Apple Silicon, with an OpenAI and
> L215: **APIs.** OpenAI chat completions, completions, the Responses API, embeddings,

## 星数曲线

```mermaid
xychart-beta
    title "truespar/paddock 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 162 --> 175
    line [163, 164, 165, 164, 165, 167, 170, 169, 170, 172, 173, 174, 174]
```

2026-11-08 163 → 2026-12-08 174（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `15f1ef3e3c20` · [字段定义](../../DATASET.md)*
