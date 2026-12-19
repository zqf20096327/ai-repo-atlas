# itsthecsguy/loopy

⭐ 42 · Rust · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/itsthecsguy/loopy) · 个人维护

**Rust 编写的自托管 LLM 推理引擎，支持 CUDA 与 Metal**

用 Rust 编写的自托管 LLM 推理引擎，读取 GGUF 模型，提供零拷贝 mmap 权重加载、推测解码、连续批处理，并内置 OpenAI 与 Anthropic 兼容 HTTP API 及 Web UI。支持 NVIDIA CUDA 与 Apple Silicon Metal 后端，可从预编译包安装或以 Rust 1.88+ 从源码构建；Linux NVIDIA 主机需 CUDA Toolkit，Docker 镜像面向多架构 CUDA 12.9。模型可从 Hugging Face 拉取并做 SHA-256 校验，服务默认绑定 127.0.0.1，可配置 API key 与 CORS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 GGUF 模型，零拷贝 mmap 加载与推测解码（MTP/DSpark drafter）
- 内置 OpenAI /v1/chat/completions 与 Anthropic /v1/messages 兼容 API、SSE 流式与 tool calling
- 支持 CUDA（含 Blackwell sm_120 FP4 MMA kernel）与 Apple Silicon Metal/MLX 后端
- 提供预编译 tarball、cargo 源码构建与 docker compose 部署三种途径

## 适用场景

- 在本地 NVIDIA GPU 或 Apple Silicon 上自托管运行 GGUF 模型
- 以 OpenAI/Anthropic 兼容 API 为下游应用提供推理服务
- 在 RTX 5090 或 Mac 上做多用户连续批处理推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Self-hosted LLM inference engine in Rust, CUDA, and Apple Silicon Metal. Runs GGUF models with zero-copy mmap weight
> L66: `loopy serve` exposes OpenAI `/v1/chat/completions`, `/v1/completions`, `/v1/models`, Anthropic `/v1/messages`, plu

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/loopy 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 23 --> 42
    line [24, 38, 40, 41]
```

2026-12-16 24 → 2026-12-19 41（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `311bb2e0a2d8` · [字段定义](../../DATASET.md)*
