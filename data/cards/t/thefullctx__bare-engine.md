# thefullctx/bare-engine

⭐ 20 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/thefullctx/bare-engine) · [官网](https://bareengine.dev) · 组织维护

**面向 NVIDIA DGX Spark/GB10 的单二进制本地 LLM 推理引擎**

用 Rust 编写、针对 GB10 芯片 sm_121a 架构手写 CUDA 内核的推理引擎，不依赖 Python、PyTorch 或 Docker。支持 NVFP4/MXFP8/FP8/BF16 权重、无损投机解码、热切换 LoRA 适配器、262K 上下文与 NVMe 前缀缓存。通过 OpenAI 与 Anthropic 兼容 HTTP API 对外服务，可运行 systemd 后台服务并提供监控面板。仅支持注册的 Qwen 系列 MoE/稠密架构，启动时拒绝 llama、gemma3、mistral 等未注册的 Hugging Face model_type，不支持 GGUF 与 MLX 权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个约 16 MB 预编译二进制，一条命令安装
- OpenAI 与 Anthropic Messages API，可作 Claude Code 本地后端
- 原生多 LoRA：冻结 4-bit 检查点上的按请求热切换
- 无损投机解码（DFlash2/DSpark drafters）与 262K 分页 KV 池

## 适用场景

- 在 DGX Spark 上本地运行 Qwen 系列 MoE 模型
- 让 Claude Code 以本地模型作为后端运行
- 同一冻结检查点上挂载与切换多个 LoRA 微调
- 以 OpenAI/Anthropic 兼容接口向本地工具提供推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: # BARE — Blackwell Accelerated Runtime Engine
> L22: - **Fits your tools.** OpenAI and Anthropic APIs, so Claude Code runs on it fully local, plus hot-swappable LoRA ad
> L109: - **Agentic HTTP/SSE Server:** OpenAI (`/v1/chat/completions`, `/v1/completions`, `n = 1..=8`, `response_format` J

## 星数曲线

```mermaid
xychart-beta
    title "thefullctx/bare-engine 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 15 --> 21
    line [16, 17, 20, 20]
```

2026-12-16 16 → 2026-12-24 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `c2b5fea176b1` · [字段定义](../../DATASET.md)*
