# furkiak/visualStudioLocalLLMPlugin

⭐ 22 · C# · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/furkiak/visualStudioLocalLLMPlugin) · [官网](https://marketplace.visualstudio.com/publishers/VisualStudioLocalLLMPlugin-WithOllama-ExtraTool) · 个人维护

**Visual Studio 内置 AI 编码助手：本地 Ollama 或多家云模型**

面向 Visual Studio 2022/2026 用户的 AI 编码扩展插件：通过 VSIX 或 Marketplace 安装，在编辑器内提供流式对话、快捷动作（解释/重构/修错/生成测试等）、代码上下文传递、单步撤销的代码应用。本地运行时以 Ollama 为默认 provider，兼容 LM Studio 及任何 OpenAI 兼容服务器，也可接 OpenAI/Anthropic/Gemini 云端 API。API key 用 Windows DPAPI 加密存储；非 AI 部分提供不依赖模型的文本工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认支持 Ollama 本地模型，兼容 LM Studio、llama.cpp、vLLM、Jan、LocalAI 等 OpenAI 兼容服务器
- 解释/重构/修错/文档/单元测试/评审等一键快捷动作，流式输出，Esc 可中断
- 代码应用带缩进匹配与单步撤销（编辑器事务），支持局部应用
- 思考型模型（DeepSeek-R1、Qwen3、gpt-oss 等）的思考过程单独展示

## 适用场景

- 在 Visual Studio 内对选中代码调用本地模型做解释、重构与修错
- 数据不出本机的私有代码辅助开发
- 用一套界面在本地与云端多个模型 provider 之间切换

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: Run models locally with **Ollama** or **LM Studio**, or use **OpenAI**, **Anthropic** and **Google Gemini** — with s
> L100: ## 🔌 Supported providers
> L115: **From the Visual Studio Marketplace (recommended)** — in Visual Studio open **Extensions ▸ Manage Extensions**, s

## 星数曲线

```mermaid
xychart-beta
    title "furkiak/visualStudioLocalLLMPlugin 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-13", "2026-12-26"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-27 20 → 2026-12-26 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9338c319aad6` · [字段定义](../../DATASET.md)*
