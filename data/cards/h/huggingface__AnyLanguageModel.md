# huggingface/AnyLanguageModel

⭐ 998 · Swift · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/huggingface/AnyLanguageModel) · 组织维护

**为 Swift 开发者提供 Apple Foundation Models 的可替换同构 API 与多模型后端**

Swift 包，提供与 Apple Foundation Models 框架 API 兼容的替换实现，开发者只需更改 import 语句即可切换。通过 trait 机制按需启用后端：Apple 端侧/私有云计算、Core ML、MLX、llama.cpp（GGUF）、Ollama、Anthropic、Gemini、OpenAI 等。支持引导生成（@Generable/@Guide）、工具调用、图像输入，并给出 BYO Keychain 与代理服务器两种 API 凭据管理方案。要求 Swift 6.3+，覆盖 iOS/macOS/watchOS/tvOS/visionOS/Linux/WASI。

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

- 更改 import 即可从 FoundationModels 切换，API 兼容
- trait 机制按需启用后端，减小二进制体积与构建时间
- 支持 @Generable/@Guide 引导生成与工具调用（Core ML 除外）
- BYO Keychain 与 OAuth 代理两种凭据安全方案

## 适用场景

- iOS/macOS 应用中把 Apple 端侧模型替换为 Ollama 或云端模型
- 同一套 Swift 代码在多个语言模型后端之间切换
- 在 Swift 应用中实现结构化输出与工具调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Swift package that provides a drop-in replacement for
> L43: - [x] Ollama HTTP API
> L75: allowing you to opt-in only to the language model backends you need.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/AnyLanguageModel 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 984 --> 998
    line [985, 986, 987, 990, 989, 990, 991, 992, 993, 994, 995, 996, 997, 997]
```

2026-11-17 985 → 2026-12-16 997（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e8a850c9aa9c` · [字段定义](../../DATASET.md)*
