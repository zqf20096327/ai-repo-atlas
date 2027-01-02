# landrix/mORMot2-ai

⭐ 15 · Pascal · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/landrix/mORMot2-ai) · 个人维护

**面向 Free Pascal/Delphi 开发者的 mORMot2 AI 扩展：MCP、LLM 客户端、RAG**

作为 mORMot2 的 mormot.ai.* 扩展库，覆盖 MCP 服务器（stdio/HTTP/Streamable HTTP、OAuth 2.1 可选）、OpenAI 线协议与 Anthropic 原生驱动、嵌入、向量检索与 RAG。内置纯 Object Pascal 推理引擎，读取 safetensors 与 llama.cpp GGUF 文件运行 Qwen3、Qwen2.5、gpt-oss、Gemma 4 等解码器与 BGE-M3 嵌入，CPU（NEON/AVX2）、Vulkan、CUDA 后端，无需 Python 或外部动态库。测试覆盖 Windows x64/x86/ARM64、Linux、macOS，Delphi 7 至 13 与 FPC 3.2.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内置纯 Pascal 推理引擎，读取 GGUF/safetensors 运行 Qwen3、Gemma 4 等与 BGE-M3
- MCP 服务器支持 stdio、HTTP、Streamable HTTP 与可选 OAuth 2.1
- 向量库在 mORMot SQLite 内实现，测试规模 2 million × 1024
- 负载调节器按 CPU/GPU 温度阈值控制批量任务节奏

## 适用场景

- 在 Delphi/FPC 应用中接入 LLM 客户端与嵌入能力
- 用 Pascal 服务端托管 MCP 工具供 agent 调用
- 在无 Python 环境下本地运行嵌入与小型对话模型
- 构建基于 SQLite 向量检索的 RAG 流水线

## 场景标签

`RAG` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L3: A **mORMot-native** AI extension for **Free Pascal** and **Delphi 7 to 13** — the same
> L4: compiler range as mORMot2. It covers the Model Context Protocol, LLM clients, embeddings,
> L29: |**LLM clients**|`mormot.ai.llm[.openai/.anthropic/.native/.sse/.structured]`|OpenAI wire as lingua franca (OpenAI,

## 星数曲线

```mermaid
xychart-beta
    title "landrix/mORMot2-ai 星数(近 3 点)"
    x-axis ["2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-28 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ec17422d262a` · [字段定义](../../DATASET.md)*
