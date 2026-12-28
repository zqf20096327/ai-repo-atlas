# surya-koritala/Glyd

⭐ 182 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**给本地/多卡用户运行开源 LLM 的 Rust 推理引擎，带无损压缩**

用 Rust 编写、自带 CUDA kernel 的开源 LLM 推理引擎，提供从笔记本 GPU 到多 GPU 服务器的运行能力。核心机制：对模型权重做无损或有损压缩（penguin 到 hummingbird 五档），按本机 GPU/RAM/磁盘资源规划模型分布，并提供 OpenAI/Anthropic/Ollama 兼容 API、结构化输出、后台服务、Prometheus 指标与遥测。支持 GGUF、AWQ、GPTQ 等多种检查点格式的读取解码，按模型家族而非单个模型提供支持。Linux/Windows 有安装脚本，源码构建需 CUDA toolkit 12.8+。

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

- 五档压缩级别（无损约 10.8 bits/weight 至专家层 2-3 bits）与自动选档 planner
- OpenAI/Anthropic/Ollama 兼容 API 与 GPU 上的 JSON schema 约束输出
- 多 GPU 分层/共享与跨机器 glyd cluster（实验性）
- glyd fit/run/serve 三步流程与 glyd doctor 机器检查

## 适用场景

- 在有限显存的笔记本 GPU 上运行开源大模型
- 为现有工具链接入 OpenAI/Anthropic 兼容的本地 API
- 多卡服务器上跨卡部署模型并监控运行指标
- 压缩存放于对象存储的大体积模型文件

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L22: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs. One program, no Python.
> L142: |APIs|OpenAI (Chat Completions, Responses), Anthropic Messages, Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-28"]
    y-axis "stars" 181 --> 188
    line [186, 187, 186, 187, 186, 185, 184, 183, 182, 183, 182, 182]
```

2026-11-29 186 → 2026-12-28 182（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `948049fabe35` · [字段定义](../../DATASET.md)*
