# huggingface/AnyLanguageModel

⭐ 1,001 · Swift · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/huggingface/AnyLanguageModel) · 组织维护

**为 Apple Foundation Models 提供兼容 API 的 Swift 包，接入多模型后端**

Swift 包，提供与 Apple Foundation Models 框架 API 兼容的替代实现，开发者只需更改 import 语句即可切换；额外扩展（如图像输入）在文档中标记。支持 Apple 端侧/私有云计算、Core ML、MLX、llama.cpp、Ollama 及多家云端 API，通过 Swift 6.1 traits 按需启用重型依赖以控制包体积。要求 Swift 6.3+/Xcode 26.4+，支持 iOS/macOS/tvOS/watchOS/visionOS、Linux 与 WASI。README 还给出 API 凭据管理的 BYO Keychain 与代理服务器两种安全方案。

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

- 与 Apple Foundation Models API 兼容，仅改 import 即可替换
- 支持 Core ML/MLX/llama.cpp/Ollama/Anthropic/Gemini/OpenAI 等多后端
- Swift 6.1 traits 按需启用后端依赖，控制二进制体积
- 全后端支持 @Generable 引导生成（Core ML 除外工具调用）

## 适用场景

- iOS/macOS 应用在 Apple 端侧模型与云端/本地模型间切换
- 复用 FoundationModels 代码接入 Anthropic/Gemini/OpenAI 等 API
- 在 Apple 平台上通过 MLX 或 llama.cpp 运行本地 GGUF/Core ML 模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Swift package that provides a drop-in replacement for
> L36: ### Supported Providers
> L42: - [x] llama.cpp (GGUF models)

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/AnyLanguageModel 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 985 --> 1002
    line [986, 987, 990, 989, 990, 991, 992, 993, 994, 995, 996, 997, 998, 1001]
```

2026-11-19 986 → 2026-12-18 1,001（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e5b725b5a674` · [字段定义](../../DATASET.md)*
