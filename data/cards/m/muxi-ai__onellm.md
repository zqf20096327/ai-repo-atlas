# muxi-ai/onellm

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/muxi-ai/onellm) · [官网](https://muxi.org) · 组织维护

**多提供商 LLM 统一接入的 Python 库，OpenAI 客户端即插替换**

provider-agnostic 的 Python 库，按 OpenAI 客户端 API 模式设计，改 import 即可接入 22 个提供商、约 300+ 模型。内置语义缓存、自动回退链、重试、连接池与流式支持，支持多模态（文本/图像/音频）。本地侧提供 Ollama、llama.cpp 运行与内置 GGUF/HuggingFace 下载 CLI，另有 local/ 嵌入提供商（ONNX 优先，PyTorch 回退）。Apache-2.0 许可，pip 安装，Extras 按需引入缓存/CUDA/PyTorch 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容接口，改 import 即接入 22 个提供商、300+ 模型
- 语义缓存、自动回退链、自动重试与连接池等可靠性机制
- 本地运行支持 Ollama 与 llama.cpp，内置 GGUF 模型下载 CLI
- local/ 嵌入提供商默认 ONNX Runtime，可选 CUDA/PyTorch Extras

## 适用场景

- 现有 OpenAI 代码不改结构即可切换/增加多个模型提供商
- 为应用配置备用模型链，主模型失败时自动回退
- 通过缓存与流式支持降低调用成本与延迟
- 本地运行 GGUF 模型或生成 HuggingFace 嵌入向量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L33: **OneLLM** is a lightweight, provider-agnostic Python library that offers a unified interface for interacting with 
> L35: The library follows the OpenAI client API design pattern, making it familiar to developers already using OpenAI and
> L107: ## 🌐 Supported Providers

## 星数曲线

```mermaid
xychart-beta
    title "muxi-ai/onellm 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-11-12 52 → 2026-12-11 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3ee7c56b8b70` · [字段定义](../../DATASET.md)*
