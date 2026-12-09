# eullm/eullm

⭐ 63 · Python · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/eullm/eullm) · [官网](https://www.eullm.eu) · 组织维护

**本地 GGUF 模型运行时：提供 OpenAI/Ollama 兼容 API 与审计记录**

单一二进制的本地 GGUF 模型运行时，覆盖 Linux/macOS/Windows，提供 OpenAI、Ollama 和 Anthropic 兼容 API 与内置聊天界面。支持 CPU/GPU、CUDA/ROCm/Vulkan/Metal 构建，从 ARM 板到 EuroHPC 超算运行；含连续批处理、KV 缓存量化与复用、微调（eullm finetune）、嵌入模型、工具调用，以及 /v1/systemone 决策接口——输出各选项概率并写入本地审计记录。无遥测、无外部 API，审计设计面向 EU AI Act 记录要求。AGPL-3.0 另有商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个二进制同时启动聊天 UI 与 Ollama/OpenAI/Anthropic 兼容 API（端口 11434）
- /v1/systemone 决策接口：读取模型对每个选项的概率而不生成文本，写入本地审计记录
- 支持 CUDA、ROCm、Vulkan、Metal 与 CPU 构建，运行环境覆盖 ARM 板到 EuroHPC 超算
- eullm finetune 在本地文本上训练小模型并输出新 GGUF

## 适用场景

- 在本地运行 GGUF 模型并接入现有 OpenAI 客户端、Open WebUI、LangChain 或 n8n
- 需要本地审计记录以满足 EU AI Act 记录保留要求的部署
- 让 Claude Code 等编码代理运行在本地模型上
- 从文本文件微调出面向自身领域的 GGUF 模型

## 场景标签

`推理引擎` `微调` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A local runtime for GGUF models: one binary for Linux, macOS and Windows, with OpenAI- and Ollama-compatible APIs.
> L81: |🚀 **It starts with one command**|One binary and `eullm run`: the chat UI and the Ollama, OpenAI and Anthropic APIs
> L25:  AGPL-3.0-or-later. Copyright held by I3K Technologies Srl , which also offers EuLLM under a separate commercial li

## 星数曲线

```mermaid
xychart-beta
    title "eullm/eullm 星数(近 7 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-16", "2026-11-20", "2026-11-30", "2026-12-07", "2026-12-09"]
    y-axis "stars" 60 --> 64
    line [61, 62, 63, 61, 62, 63, 63]
```

2026-11-10 61 → 2026-12-09 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `28503cefbbb1` · [字段定义](../../DATASET.md)*
