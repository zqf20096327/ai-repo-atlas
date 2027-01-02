# huggingface/AnyLanguageModel

⭐ 1,008 · Swift · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/huggingface/AnyLanguageModel) · 组织维护

**为 Swift 开发者提供兼容 Apple Foundation Models API 的多后端语言模型接入层**

一个 Swift 包，是对 Apple Foundation Models framework 的 API 兼容替代品，开发者只需把 import 语句从 FoundationModels 改为 AnyLanguageModel 即可切换。支持多种模型后端，包括 Apple Foundation Models、Core ML、MLX、llama.cpp（GGUF）、Ollama、Anthropic、Gemini、OpenAI 等，通过 Swift 6.1 traits 按需启用后端依赖以控制二进制体积。提供引导式生成、图像输入、文档 OCR 等 API 能力，并给出 BYO key 与代理服务器两种 API 凭证管理方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Apple Foundation Models、Core ML、MLX、llama.cpp、Ollama、OpenAI、Anthropic、Gemini 等多种后端
- 通过 Swift 6.1 traits 按需启用后端依赖，控制二进制体积与构建时间
- 支持 @Generable/@Guide 引导式生成与多提供方图像输入
- 提供 BYO key 与代理服务器两种 API 凭证管理方案

## 适用场景

- 将现有基于 Foundation Models 的 Swift 应用接入第三方或本地模型后端
- 在 iOS/macOS 应用中按需启用 MLX 或 llama.cpp 本地模型推理
- 在客户端应用中安全地管理多提供方 API 凭证

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Swift package that provides a drop-in replacement for
> L4: Apple's Foundation Models framework
> L36: ### Supported Providers
> L75: allowing you to opt-in only to the language model backends you need.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/AnyLanguageModel 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 993 --> 1006
    line [994, 995, 996, 997, 998, 1001, 1002, 1004, 1005, 1005]
```

2026-12-03 994 → 2027-01-02 1,005（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6e99fe71f990` · [字段定义](../../DATASET.md)*
