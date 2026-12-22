# G0ldd1/ruby-gfx906

⭐ 70 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/G0ldd1/ruby-gfx906) · 个人维护

**面向 AMD gfx906 显卡的 GGUF 本地 LLM 推理引擎**

为 MI50、MI60、Radeon VII、Radeon Pro VII（gfx906）设计的 LLM 推理引擎，读取与 llama.cpp 相同的 GGUF 文件，自带 GPU kernel（原生量化 matvec、int8 prefill GEMM、MTP 投机解码），加载时无损重排权重。提供 OpenAI 兼容服务器及 Ollama、Anthropic API，支持流式、工具调用、结构化输出、嵌入与重排；上下文最高 1M（KV cache 放主机内存），支持单卡或双卡（层分割/张量分割）。以单一 Docker 镜像分发，内置终端聊天 Ruby-Harness；模型经 KLD 门限与 llama.cpp 输出比对。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 GGUF 文件，自有 GPU kernel 与 MTP 无损投机解码
- OpenAI、Ollama、Anthropic 三种 API 兼容的服务器，支持流式/工具调用/嵌入/重排
- 单卡或双卡运行（层分割、张量分割、整卡副本三种模式）
- 模型加载前检查显存适配并自动选择最大上下文

## 适用场景

- 在 MI50/MI60 等旧款 AMD 卡上本地跑 Qwen 类 GGUF 模型
- 起一个 OpenAI 兼容服务器给 Open WebUI、SillyTavern 等客户端用
- 用双 16GB 显卡通过层分割装下更大的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Ruby: an LLM inference engine for AMD MI50, MI60, Radeon VII and Radeon Pro VII (gfx906)
> L20: the same GGUF files as llama.cpp and ships as one Docker image with an OpenAI-compatible server. How we measured, a
> L114: - **Server:** OpenAI, Ollama and Anthropic APIs, streaming, tool calls, thinking, structured output, embeddings,

## 星数曲线

```mermaid
xychart-beta
    title "G0ldd1/ruby-gfx906 星数(近 14 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 76
    line [8, 9, 16, 21, 23, 26, 32, 40, 44, 51, 52, 56, 63, 70]
```

2026-12-07 8 → 2026-12-22 70（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b3ccdfc461ff` · [字段定义](../../DATASET.md)*
