# huggingface/AnyLanguageModel

⭐ 1,005 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/huggingface/AnyLanguageModel) · 组织维护

**给 Swift 开发者的 Apple Foundation Models 兼容替代库，可接入自定义模型**

Swift 包，提供与 Apple Foundation Models 框架 API 兼容的替代实现，开发者只需替换 import 语句即可切换。通过 trait 机制按需启用后端：Core ML、MLX、llama.cpp 等本地模型，以及 Ollama、Anthropic、Google Gemini、OpenAI 等远程 API。在 Apple 原有 API 之上扩展了图片输入、文档 OCR（示例用 GLM-OCR）、引导生成等能力。README 详述 BYO 与代理服务器两种 API 凭据管理方式及其权衡，要求 Swift 6.3+ 并列出各平台的可用性限制。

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

- 改一行 import 即可替换 Apple Foundation Models 框架
- 支持 10 类模型提供方：Apple 本地/云端、Core ML、MLX、llama.cpp、Ollama、Anthropic、Gemini、OpenAI 等
- Swift trait 按需启用后端，减小二进制体积与构建时间
- 扩展图片输入与文档 OCR（GLM-OCR）能力

## 适用场景

- 让 iOS/macOS 应用突破单一系统模型限制，接入多模型后端
- 用 @Generable/@Guide 获得强类型结构化输出
- 在设备端用 MLX/GGUF 模型运行语言模型会话
- 从文档图片读取文本、表格与公式

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Swift package that provides a drop-in replacement for
> L34: ## Features
> L36: ### Supported Providers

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9420a8cf3749` · [字段定义](../../DATASET.md)*
