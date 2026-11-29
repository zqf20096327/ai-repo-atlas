# surya-koritala/Glyd

⭐ 186 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**开源 LLM 推理引擎：带无损 GPU 压缩，单机到多卡部署**

用 Rust 编写、自带 CUDA kernel 的开源 LLM 推理引擎。提供五档压缩级别（penguin 无损及 kestrel/wren 等有损档），planner 根据机器的 GPU、RAM 与磁盘规划模型存放与压缩档位；KV cache 为 bf16 分页，可请求 12-bit 无损分页。以 OpenAI、Anthropic、Ollama 兼容 API 提供服务，支持多 GPU 分层与跨机集群（Beta）、结构化输出、Prometheus 指标与 OpenTelemetry。单程序无 Python 依赖。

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

- 无损压缩档 penguin 与按机器自动规划的 planner
- OpenAI/Anthropic/Ollama 三种兼容 API，单一程序、无 Python
- 多 GPU 分层与跨机部署（Starlings，Beta）
- 支持按模型家族识别（config.json），任意大小或微调版本可运行

## 适用场景

- 在显存不足的 GPU 上以更高压缩档运行开源模型
- 为现有 OpenAI/Anthropic/Ollama 客户端工具提供本地推理后端
- 多 GPU 服务器或多机集群部署大模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L22: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs. One program, no Python.
> L114: |APIs|OpenAI (Chat Completions, Responses), Anthropic Messages, Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-29"]
    y-axis "stars" 173 --> 333
    line [320, 318, 211, 200, 190, 187, 186, 186]
```

2026-10-27 320 → 2026-11-29 186（-134）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cd571c23b055` · [字段定义](../../DATASET.md)*
