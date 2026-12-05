# surya-koritala/Glyd

⭐ 187 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**面向开发者的高效开源 LLM 推理引擎，支持无损 GPU 压缩**

使用 Rust 和自研 CUDA kernels 构建的 LLM 开源推理引擎。其特点是对模型权重进行无损（或可控的有损）压缩，将模型规划至可用的 GPU、RAM 和磁盘上，并提供兼容 OpenAI、Anthropic 和 Ollama 的 API 服务。支持单程序运行，无需 Python 环境。提供从笔记本 GPU 到多 GPU 服务器等多种硬件支持。开发者可以通过 shell 脚本在 Linux 和 Windows 上安装。适用于需要服务开源 LLM 的开发者。支持多种模型系列和结构化输出。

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

- 基于 Rust 的自研 CUDA kernels，无需 Python 依赖
- 支持无损及可调有损压缩（5 个等级），自动规划模型至可用硬件
- 提供 OpenAI、Anthropic 及 Ollama 兼容 API
- 支持多 GPU 及多机器分布式部署（Beta）

## 适用场景

- 在显存受限的本地 GPU 上运行压缩后的开源 LLM
- 构建兼容 OpenAI/Anthropic/Ollama 的推理服务端点
- 跨多 GPU 和多机器部署大模型推理集群

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L22: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs. One program, no Python.
> L136: |APIs|OpenAI (Chat Completions, Responses), Anthropic Messages, Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-23", "2026-12-03", "2026-12-05"]
    y-axis "stars" 173 --> 333
    line [320, 318, 211, 200, 190, 187, 186, 187, 187]
```

2026-11-02 320 → 2026-12-05 187（-133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d9f13539ebec` · [字段定义](../../DATASET.md)*
