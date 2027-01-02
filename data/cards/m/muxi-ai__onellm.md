# muxi-ai/onellm

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/muxi-ai/onellm) · [官网](https://muxi.org) · 组织维护

**给开发者的多供应商 LLM 统一 Python 客户端（OpenAI 兼容接口）**

OneLLM 是一个 provider-agnostic 的 Python 库，按 OpenAI 客户端 API 设计提供统一接口，覆盖 25 个供应商、约 300+ 模型（云端 API 与本地运行时）。内置语义缓存、连接池、自动 fallback 链、重试机制、流式响应与多模态支持，另带下载 GGUF/HF 模型的 CLI。面向已使用 OpenAI 客户端的开发者，宣称改 import 即可迁移；Apache-2.0 许可，通过 PyPI 安装。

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

- 25 个供应商、300+ 模型的统一 OpenAI 兼容接口
- 语义缓存、连接池、自动 fallback 链与重试机制
- 本地运行支持 Ollama 与 llama.cpp（GGUF），内置模型下载 CLI
- local/ 嵌入供应商基于 ONNX Runtime，可选 CUDA 加速

## 适用场景

- 用一套代码在多个 LLM 供应商之间切换并配置 fallback
- 为现有 OpenAI 代码接入其他云端与本地模型
- 本地下载并运行 GGUF/HuggingFace 嵌入模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L33: **OneLLM** is a lightweight, provider-agnostic Python library that offers a unified interface for interacting with 
> L107: ## 🌐 Supported Providers
> L100: |**🏠 Local LLM support**|Run models locally via Ollama and llama.cpp|

## 星数曲线

```mermaid
xychart-beta
    title "muxi-ai/onellm 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-12-04 52 → 2027-01-02 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f43b42ade60d` · [字段定义](../../DATASET.md)*
