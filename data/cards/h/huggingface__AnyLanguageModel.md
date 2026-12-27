# huggingface/AnyLanguageModel

⭐ 1,002 · Swift · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/huggingface/AnyLanguageModel) · 组织维护

**Swift 包：兼容 Apple Foundation Models API、可接多家模型供应商**

一个 Swift 软件包，提供 Apple Foundation Models 框架的替代实现，开发者只需修改 import 语句即可切换；支持通过 traits 按需启用 Core ML、MLX、llama.cpp 等后端，从而减小二进制体积与构建时间。支持工具调用、结构化引导生成与图像输入，并给出 API 凭证的 BYO Keychain 与代理服务器两种安全管理方案。要求 Swift 6.3+/Xcode 26.4+，覆盖 iOS/macOS/tvOS/watchOS/visionOS/Linux/WASI 平台。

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

- 更换一行 import 即兼容 Apple Foundation Models API
- 支持 Apple、Core ML、MLX、llama.cpp、Ollama、Anthropic、Gemini、OpenAI 等多种模型后端
- 通过 Swift traits 按需启用后端依赖，控制二进制体积与构建时间
- 支持 @Generable/@Guide 引导生成、图像输入与工具调用

## 适用场景

- iOS/macOS 应用中把基于 Foundation Models 的代码切换到其他模型供应商
- 在 Apple 平台上用 Swift 统一接入本地与云端语言模型
- 需要结构化输出、图像输入或工具调用的 Swift 应用集成 LLM

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Swift package that provides a drop-in replacement for
> L34: ## Features
> L43: - [x] Ollama HTTP API

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/AnyLanguageModel 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-26", "2026-12-27"]
    y-axis "stars" 992 --> 1003
    line [993, 994, 995, 996, 997, 998, 1001, 1002, 1002]
```

2026-11-28 993 → 2026-12-27 1,002（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dc2d468a87a2` · [字段定义](../../DATASET.md)*
