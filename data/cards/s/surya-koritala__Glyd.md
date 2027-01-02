# surya-koritala/Glyd

⭐ 187 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**本地/多GPU 服务器运行开源 LLM 的 Rust 推理引擎**

用 Rust 编写、自带 CUDA kernel 的开源 LLM 推理引擎：对模型权重做无损或可选的有损压缩（5 个压缩等级），按机器的 GPU/RAM/磁盘自动规划模型放置，并通过 OpenAI、Anthropic、Ollama 兼容 API 提供服务。支持单机多 GPU 切分、多机集群（实验性）、后台服务多模型共载与 LRU 卸载。安装脚本一键安装；Windows 与 AMD、Apple Silicon 路径处于 preview 状态；v0.29.0–v0.32.1 曾以 BUSL-1.1 发布，现为 Apache-2.0。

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

- 5 级权重压缩（penguin 无损至 hummingbird 2-3 bit MoE），规划器自动选级
- OpenAI / Anthropic / Ollama 兼容 API 与结构化输出（GPU 端约束）
- 单机多 GPU 与多机集群（glyd cluster，实验性）
- glyd fit/run/serve/workflow：规划、终端聊天、API 服务与后台多模型调度

## 适用场景

- 在显存不足的机器上通过压缩运行更大的开源模型
- 为本地开发工具与 Agent 提供兼容 OpenAI/Ollama 的 API 端点
- 单台多 GPU 服务器或多机集群上部署大参数模型
- 运维场景：健康检查、Prometheus 指标、OpenTelemetry 追踪

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L24: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L26: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs.
> L155: |APIs|OpenAI (Chat Completions, Responses), Anthropic Messages, Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 181 --> 188
    line [187, 186, 187, 186, 185, 184, 183, 182, 183, 182, 183, 186, 186]
```

2026-12-04 187 → 2027-01-02 186（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f625cd8d43a3` · [字段定义](../../DATASET.md)*
