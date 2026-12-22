# huggingface/AnyLanguageModel

⭐ 1,001 · Swift · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/huggingface/AnyLanguageModel) · 组织维护

**Apple FoundationModels 的 API 兼容 Swift 替代库，支持自定义模型提供方**

Swift 包，提供与 Apple Foundation Models 框架 API 兼容的接口，开发者仅需更改 import 语句即可切换；支持多后端模型提供方（Apple 本地/云、Core ML、MLX、llama.cpp、Ollama、Anthropic、Gemini、OpenAI 等），通过 Swift Package traits 按需启用后端依赖。功能覆盖 guided generation（@Generable/@Guide 强类型输出）、图像输入、Tool 调用与工具执行观察，并说明各 provider 的能力差异。面向 Swift/iOS/macOS 应用开发者，要求 Swift 6.3+ 与对应系统版本。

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

- 更改 import 语句即可替换 FoundationModels 的 drop-in 接口
- 通过 traits 按需启用 CoreML/MLX/Llama 等后端，减小二进制体积
- 所有 on-device 模型支持 guided generation，多数 provider 支持图像输入与 Tool 调用
- 给出 BYO Keychain 与代理服务器两种 API 凭据安全方案

## 适用场景

- 在 Swift 应用中使用非 Apple 的语言模型后端而不改业务代码
- 为 iOS/macOS 应用接入本地 GGUF 或 MLX 模型
- 为生产应用设计 API key 的安全托管方案

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Swift package that provides a drop-in replacement for
> L34: ## Features
> L48: - [x] Open Responses (multi-provider Responses API–compatible endpoints)

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/AnyLanguageModel 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 988 --> 1002
    line [989, 990, 991, 992, 993, 994, 995, 996, 997, 998, 1001, 1001]
```

2026-11-23 989 → 2026-12-22 1,001（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d22846ca0209` · [字段定义](../../DATASET.md)*
