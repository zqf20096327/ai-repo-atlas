# surya-koritala/Glyd

⭐ 182 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**本地 LLM 推理引擎：无损压缩权重并在 GPU 规划运行**

Rust 编写的开源 LLM 推理引擎，自带 CUDA kernel，无 Python 依赖。核心机制：对模型权重做无损或有损压缩（penguin/kestrel/linnet/wren/hummingbird 五档），按本机 GPU、内存与磁盘情况规划模型分布，并以 OpenAI/Anthropic/Ollama 兼容 API 提供服务；支持多 GPU、集群（实验性）、后台服务与 Prometheus/OpenTelemetry 监控。安装需 NVIDIA GPU 与 R535+ 驱动，AMD 为开发构建，macOS 与 CPU 后端为预览/慢速路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五档压缩级别，penguin 档无损、hummingbird 针对 MoE 层
- 按机器硬件自动规划模型在 GPU/RAM/NVMe 上的分布
- 提供 OpenAI、Anthropic、Ollama 三种兼容 API
- 支持 GGUF 及 AWQ/GPTQ/NVFP4/MLX 等 checkpoint 格式解码

## 适用场景

- 在本地笔记本 GPU 或多卡服务器上运行开源模型
- 为 Open WebUI、Continue、Claude Code 等工具提供本地 API
- 单机放不下的大模型经压缩后在本机运行
- 对象存储文件的通用无损压缩（glyd compress）

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L22: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs. One program, no Python.
> L139: |APIs|OpenAI (Chat Completions, Responses), Anthropic Messages, Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 181 --> 188
    line [186, 187, 186, 187, 186, 185, 184, 183, 182, 182]
```

2026-11-24 186 → 2026-12-23 182（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `88c77b0308b5` · [字段定义](../../DATASET.md)*
