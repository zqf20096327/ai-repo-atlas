# surya-koritala/Glyd

⭐ 187 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**面向开源 LLM 的 Rust 推理引擎：无损压缩权重并规划到本地 GPU**

用 Rust 编写、自带 CUDA kernel 的开源 LLM 推理引擎：对模型权重做无损或有损压缩（penguin/kestrel/linnet/wren/hummingbird 五档），按本机 GPU、内存与磁盘规划模型布局，并提供 OpenAI、Anthropic、Ollama 兼容 API。支持按模型家族（Gemma、Qwen、Llama 等 20+ 家族）运行任意尺寸或微调版本，可读取 Hugging Face Hub 或 16-bit GGUF 文件。支持单机多卡与多机集群（Beta）。Linux 需 NVIDIA GPU 与驱动，Windows 为 preview。另有独立的对象存储文件压缩工具。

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

- 五档压缩级别：无损 penguin 到专家层 2-3 bit 的 hummingbird
- planner 按本机 GPU/RAM/磁盘自动选择压缩级别
- 提供 OpenAI、Anthropic、Ollama 兼容 API 与结构化输出
- 支持单机多卡切分与多机 Starlings 集群（Beta）

## 适用场景

- 在显存不足以装下原模型的 GPU 上以压缩档运行开源 LLM
- 为 Open WebUI、Continue、Claude Code 等工具提供本地 API 后端
- 多 GPU 服务器上切分大模型或跨机器组集群推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L120: |APIs|OpenAI (Chat Completions, Responses), Anthropic Messages, Ollama|
> L22: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs. One program, no Python.

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-23", "2026-12-03", "2026-12-04"]
    y-axis "stars" 173 --> 333
    line [320, 318, 211, 200, 190, 187, 186, 187, 187]
```

2026-11-01 320 → 2026-12-04 187（-133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `398d82251e05` · [字段定义](../../DATASET.md)*
