# vlang-science/llama.v

⭐ 24 · V · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vlang-science/llama.v) · [官网](https://vlang-science.github.io/llama.v/) · 个人维护

**用 V 编写的 GGUF 模型命令行推理引擎，提供 llama.cpp 兼容接口**

llama.v 是一个以 V 语言实现的命令行工具，读取 GGUF 格式的小型模型（Llama、Qwen、Gemma、GPT-2、LFM2）生成文本，支持 CPU、Vulkan、CUDA、Metal、OpenCL 后端。提供 llama.cpp 的 1:1 替换子命令（cli/server/bench/embedding/tokenize），llama-server 暴露 OpenAI 兼容与原生 HTTP/SSE 端点及共享前缀 KV 缓存。功能覆盖 GBNF/JSON Schema 约束采样、图像与音频输入、嵌入、投机解码、LoRA 适配器与控制向量。从源码用 v install 与 v -prod 构建，仓库内置 1.2 MB 示例模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成 GGUF 模型文本，支持 Llama/Qwen/Gemma/GPT-2/LFM2 与 CPU、Vulkan、CUDA、Metal、OpenCL 后端
- 按 argv[0] 自动分发为 llama-cli/llama-server 等子命令，可零改动替换 llama.cpp 供 OpenWebUI、LangChain、Continue 等工具调用
- llama-server 提供 OpenAI 兼容端点、SSE 流式、共享前缀 KV 缓存与 API key 常量时间校验
- 支持 GBNF/JSON Schema 约束生成、图像/音频多模态输入、嵌入、投机解码与 LoRA 适配器

## 适用场景

- 在本地用小型 GGUF 模型生成文本、嵌入或转录音频
- 为已有 llama.cpp 脚本和客户端换用本推理引擎
- 通过 llama-server 的 OpenAI 兼容接口接入现有工具链

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: llama.v is a command-line tool written in V that generates text with small GGUF models, including Llama, Qwen, Gemm
> L74: `llama-v` dispatches automatically by `argv[0]` basename or explicit subcommand (`cli`, `server`, `bench`, `embeddi
> L92: - OpenAI-compatible: `POST /v1/chat/completions` (JSON + SSE `stream: true` + `response_format` JSON Schema to GBNF

## 星数曲线

```mermaid
xychart-beta
    title "vlang-science/llama.v 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2027-01-02"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-12-13 21 → 2027-01-02 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `30ded77c6007` · [字段定义](../../DATASET.md)*
