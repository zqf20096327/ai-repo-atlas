# muxi-ai/onellm

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/muxi-ai/onellm) · [官网](https://muxi.org) · 组织维护

**统一的 LLM 接入 Python 库：一份 OpenAI 兼容 API 调用多提供商数百模型**

Provider 无关的 Python 库，仿照 OpenAI 客户端 API 设计，开发者仅需更换 import 语句即可在现有应用中接入 25 个提供商、约 300+ 模型（云端 API 与本地运行时）。内置语义缓存（宣称 50-80% 成本节省）、连接池、自动重试与可配置 fallback 链、流式输出与多模态支持；附带 CLI 用于从 HuggingFace 下载 GGUF 模型及本地嵌入模型。本地嵌入默认走 ONNX Runtime，无 ONNX 权重时可回退 PyTorch（需另装 extra）。pip 安装，Apache-2.0 许可。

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

- OpenAI 兼容接口，25 提供商 / 300+ 模型统一接入
- 语义缓存、自动 fallback 链与重试机制
- 本地运行支持 Ollama、llama.cpp 与 local/ 嵌入（ONNX 优先）
- 内置 CLI 从 HuggingFace 下载 GGUF 与嵌入模型，支持 revision 固定

## 适用场景

- 在一个应用中接入多家模型提供商并统一管理调用
- 现有 OpenAI 代码库迁移到多提供商/本地模型
- 为 LLM 调用添加缓存、重试与降级以提高可靠性
- 本地运行 GGUF 模型或生成嵌入向量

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
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-11-30 52 → 2026-12-29 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `17d101fd5993` · [字段定义](../../DATASET.md)*
