# huggingface/AnyLanguageModel

⭐ 1,001 · Swift · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/huggingface/AnyLanguageModel) · 组织维护

**Swift 开发者的 Apple FoundationModels API 兼容替代库，可接入自定义模型提供方**

一个 Swift package，提供 Apple Foundation Models 框架的 API 兼容替代，用户只需将 import 语句替换即可迁移（L8-L11）。支持多种模型提供方：Apple Foundation Models、Core ML、MLX、llama.cpp、Ollama、Anthropic、Google Gemini、OpenAI 等（L38-L48）。通过 Swift 6.1 traits 按需引入后端依赖以减小二进制体积（L73-L90）。扩展功能包括 guided generation、图像输入、Tool 调用等，并提供 BYO Keychain 与 Proxy Server 两种凭据管理方案。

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

- drop-in 替代：仅需更改 import 语句即可从 FoundationModels 迁移
- 多后端支持：Apple/Core ML/MLX/llama.cpp/Ollama/Anthropic/Gemini/OpenAI
- Swift traits 按需启用后端依赖，减小二进制体积与构建时间
- 支持 guided generation、图像输入与 Tool 调用

## 适用场景

- 在 Swift 应用中绕过 FoundationModels 平台限制，接入云端或本地 LLM
- 统一 API 层切换不同模型提供方而无需改写业务代码
- 在 iOS/macOS 应用中用 MLX 或 llama.cpp 运行本地模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Swift package that provides a drop-in replacement for
> L34: ## Features
> L36: ### Supported Providers

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/AnyLanguageModel 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 986 --> 1002
    line [987, 990, 989, 990, 991, 992, 993, 994, 995, 996, 997, 998, 1001, 1001]
```

2026-11-20 987 → 2026-12-19 1,001（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b45271ba72b8` · [字段定义](../../DATASET.md)*
