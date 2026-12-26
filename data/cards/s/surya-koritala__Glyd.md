# surya-koritala/Glyd

⭐ 182 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**单程序 Rust 推理引擎：本地/多GPU压缩运行开源LLM**

以 Rust 编写、自带 CUDA 内核的开源 LLM 推理引擎，自称无需 Python 运行环境。机制上对模型权重做无损或可选有损压缩（penguin/kestrel/linnet/wren/hummingbird 五档），按本机 GPU、内存与磁盘规划模型分布后运行或对外服务，提供 OpenAI、Anthropic 与 Ollama 兼容 API，支持 JSON schema 结构化输出、工具调用、Prometheus 指标与多机集群。面向希望在自有硬件上部署开源模型的服务端使用者，限制包括需 NVIDIA GPU（R535+ 驱动）与对应 CUDA 工具链编译。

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

- 五档压缩等级（penguin 为无损，其余按位宽有损）
- 按 GPU/RAM/磁盘的自动规划器（glyd fit）与多 GPU 分层/多机集群
- 提供 OpenAI、Anthropic、Ollama 兼容 API 与结构化输出、工具调用
- 支持 GGUF 及 AWQ/GPTQ/NVFP4 等多种量化格式解码，按模型家族识别

## 适用场景

- 在单张或多张 NVIDIA GPU 上本地部署开源 LLM 并供工具调用
- 笔记本 GPU 内存不足时以有损压缩档运行更大模型
- 为 Open WebUI、Continue 等工具提供兼容 API 后端

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L22: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs. One program, no Python.
> L141: |APIs|OpenAI (Chat Completions, Responses), Anthropic Messages, Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 181 --> 188
    line [186, 187, 186, 187, 186, 185, 184, 183, 182, 183, 182, 182]
```

2026-11-27 186 → 2026-12-26 182（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1ea4c186da25` · [字段定义](../../DATASET.md)*
