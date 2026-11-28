# surya-koritala/Glyd

⭐ 186 · Rust · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**Rust 编写的开源 LLM 推理引擎，带无损 GPU 压缩**

用 Rust 实现并自带 CUDA kernel 的开源 LLM 推理引擎：对模型权重做无损或有损压缩，按本机 GPU/RAM/磁盘规划模型分布，通过 OpenAI、Anthropic、Ollama 兼容 API 对外服务，无需 Python。提供 fit/run/serve 等 CLI 命令，支持单机多卡与多机（beta）、JSON schema 约束输出、Prometheus 指标与 OpenTelemetry 追踪。目标用户是需要本地部署运行开源 LLM 的开发者；Linux NVIDIA GPU 为主要支持平台，Windows 为预览，macOS 与 CPU-only 为规划中。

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

- 无损及多档有损压缩（penguin 至 hummingbird），由 planner 自动选择适配档位
- OpenAI/Anthropic/Ollama 兼容 API，支持 JSON schema 与 GPU 上约束的工具调用
- 按 GPU/RAM/磁盘规划模型分布，支持多卡与多机（Starlings，beta）
- 附带独立的文件无损压缩器（glyd compress/store）

## 适用场景

- 在本地 GPU 或多卡服务器上部署并服务开源 LLM
- 为需要 OpenAI 兼容 API 的工具接入本地模型后端
- 在显存不足以完整装下模型时按压缩档位运行
- 在混合专家模型的专家权重放到 RAM/NVMe 上运行大参数模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L22: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs. One program, no Python.
> L108: |APIs|OpenAI (Chat Completions, Responses), Anthropic Messages, Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 9 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-28"]
    y-axis "stars" 173 --> 333
    line [319, 320, 318, 211, 200, 190, 187, 186, 186]
```

2026-10-26 319 → 2026-11-28 186（-133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `d0e58366b531` · [字段定义](../../DATASET.md)*
