# yuuichieguchi/Phollama

⭐ 37 · C++ · MIT · 推送 2026-12-18 · [GitHub](https://github.com/yuuichieguchi/Phollama) · 个人维护

**单二进制本地 LLM 运行时，提供 OpenAI/Ollama 兼容服务**

C++20 编写的单二进制本地 LLM 推理运行时与服务器，统一两个引擎：自研 PHOTON 引擎读取 .phuf/.photon 分层模型，静态链接的 llama.cpp 引擎读取标准 .gguf 模型（Llama、Qwen、Mistral、Gemma、DeepSeek、Phi 等）。支持 Metal GPU 卸载与 CPU 回退、FlashAttention、多槽位 continuous batching、前缀亲和 KV 缓存、GBNF 语法约束输出、<think> 推理分离与工具调用。通过 hf:// 拉取模型，支持 TCP、Unix Domain Socket 与 stdio 三种服务方式。零第三方运行时依赖，需从源码 make 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双后端统一推理：PHOTON 原生引擎 + 静态链接 llama.cpp 引擎，按 magic byte 自动识别格式
- OpenAI 与 Ollama 兼容端点，支持 TCP/Unix Socket/stdio 服务方式
- GBNF 语法约束实现 json_schema 结构化输出与工具调用，think 推理内容分离
- Metal GPU 卸载 + CPU 回退，多槽位 continuous batching（默认 4 并发槽）

## 适用场景

- 在 Apple Silicon 上本地运行 .gguf 与 .phuf 模型
- 为编码 agent 提供 socket/stdio 方式的本地推理后端
- 用 OpenAI 兼容 API 服务多个本地模型目录

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Phollama** (`./build/Phollama`) is a standalone, single-binary C++20 local LLM runtime and OpenAI/Ollama-compatibl
> L22: - **Drop-In OpenAI & Ollama-Compatible Server**

## 星数曲线

```mermaid
xychart-beta
    title "yuuichieguchi/Phollama 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 40
    line [5, 6, 7, 8, 12, 15, 37, 37]
```

2026-12-09 5 → 2026-12-19 37（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6bcd6246f635` · [字段定义](../../DATASET.md)*
