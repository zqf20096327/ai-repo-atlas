# huggingface/AnyLanguageModel

⭐ 1,005 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/huggingface/AnyLanguageModel) · 组织维护

**Apple Foundation Models 的 Swift 平替包，可接入自定义模型提供商**

一个 Swift 包，提供与 Apple Foundation Models 框架 API 兼容的直接替换实现，开发者只需修改 import 语句即可切换；在此基础上扩展了图像输入等能力（扩展在文档中单独标注）。支持 Apple Foundation Models、Core ML、MLX、llama.cpp、Ollama 及 OpenAI/Anthropic/Gemini 等云端 API。通过 Swift Package Manager traits 按需引入后端依赖以控制包体积；README 还给出 BYO 与代理服务器两种 API 凭据管理方案及其权衡。要求 Swift 6.3+/Xcode 26.4+。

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

- 与 FoundationModels API 兼容，改 import 即可替换
- 支持 9 类模型后端：Apple/Core ML/MLX/llama.cpp/Ollama/OpenAI/Anthropic/Gemini/Open Responses
- SPM traits 可选启用后端依赖，减小二进制体积
- 所有设备端模型支持 @Generable 引导生成

## 适用场景

- Swift 应用在不绑定 Apple 系统模型的情况下调用本地或云端 LLM
- 在 Foundation Models 不可用的平台（Linux/WASI/旧系统）复用同一套 API
- 按需挑选模型后端以控制应用体积

## 场景标签

 · 领域:LLM 基础设施/推理接入

## 证据(README 行号)

> L3: A Swift package that provides a drop-in replacement for
> L34: ## Features
> L36: ### Supported Providers

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/AnyLanguageModel 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 993 --> 1006
    line [994, 995, 996, 997, 998, 1001, 1002, 1004, 1005]
```

2026-12-02 994 → 2027-01-01 1,005（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2d5dcebaf64e` · [字段定义](../../DATASET.md)*
