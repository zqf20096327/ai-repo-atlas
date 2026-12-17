# surya-koritala/Glyd

⭐ 184 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**单程序推理引擎：压缩后运行开放权重 LLM，兼容多 API**

用 Rust 编写、自带 CUDA kernel 的开放权重 LLM 推理引擎：对模型权重做无损或有损压缩（5 个级别），按本机 GPU/RAM/磁盘规划模型部署，通过 OpenAI/Anthropic/Ollama 兼容 API 提供服务，终端聊天或 HTTP 访问。支持多 GPU 分层与多机组网（Beta），识别模型家族而非单个模型，可读取 Hub 与 GGUF/AWQ/GPTQ 等格式。核心安装走脚本安装器；从源码构建需 CUDA toolkit 12.8+。Windows 版为预览，AMD 与纯 CPU 后端为开发/慢速状态。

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

- 5 个压缩级别（penguin 无损至 hummingbird 2-3 bit MoE 专家压缩），planner 自动选择适配级别
- 提供 OpenAI、Anthropic、Ollama 三种兼容 API 与结构化输出（GPU 端约束解码）
- 按模型家族支持：识别 config.json，支持 Gemma/Qwen/Llama/Mistral/DeepSeek 等 40+ 家族
- 单机多 GPU 分层部署、Starlings 多机运行（Beta）、Prometheus 指标与 OpenTelemetry 追踪

## 适用场景

- 在笔记本 GPU 上压缩运行大模型而不写 Python
- 为 LangChain/Open WebUI/Continue 等工具提供本地 OpenAI 兼容 API
- 多 GPU 或多机服务器上部署同一模型并监控运行状态

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L22: and disk you have, and serves it with OpenAI-, Anthropic- and Ollama-compatible APIs. One program, no Python.
> L138: |APIs|OpenAI (Chat Completions, Responses), Anthropic Messages, Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 183 --> 201
    line [200, 190, 187, 186, 187, 186, 187, 186, 185, 184]
```

2026-11-18 200 → 2026-12-17 184（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `757ad0c6d748` · [字段定义](../../DATASET.md)*
