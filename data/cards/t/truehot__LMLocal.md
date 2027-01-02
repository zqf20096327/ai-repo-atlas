# truehot/LMLocal

⭐ 39 · C# · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/truehot/LMLocal) · [官网](https://marketplace.visualstudio.com/items?itemName=7gsocvrdqco5wtvsp3nuym3pxrwnwxxr7yuow4ymkl5of6epygaa.LMLocal) · 个人维护

**Visual Studio 内置的本地/云端 LLM 编码助手扩展**

以 VSIX 扩展形式运行在 Visual Studio 2022/2026 中的 AI 编码助手：提供 IDE 内多轮对话，可执行文件编辑、构建与测试（工具默认关闭，权限分级为 No tools/Read only/Read & Write）；本地引擎（LM Studio、Ollama、Jan、Llama.cpp、Unsloth）或云提供商（Anthropic、OpenAI 及 OpenAI 兼容 API）作为后端。含多个专用 subagent（代码搜索、构建/测试、历史检索、架构与评审）、FIM 本地模型行内补全、C# 脚本执行、MCP 扩展。依赖 WebView2，不支持其他 IDE。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 LM Studio/Ollama/Jan/Llama.cpp/Unsloth 五种本地引擎与 Anthropic/OpenAI 兼容云端 API
- 文件编辑在 Changes 面板跟踪并提供一键回滚，工具默认禁用
- 专用 subagent 使用独立模型，主模型接收紧凑结果以减少 token
- 通过 MCP（stdio/http）接入外部工具，支持多模态图片附件

## 适用场景

- 在 Visual Studio 中用本地模型做代码补全与对话，代码不出本机
- 让 AI 在 IDE 内编辑文件、运行构建与测试并逐项回滚
- 为复杂任务分配代码搜索/评审等 subagent 降低 token 消耗

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **LM Local** is an AI coding assistant for Visual Studio 2022/2026 with agentic capabilities. It works with local en
> L47: - **💬 Chat & Agentic Actions** – In‑IDE chat that can edit files, build and run tests; file edits are shown in the 
> L64:  * **Cloud Providers:** Anthropic, OpenAI or any OpenAI-compatible API (DeepSeek, Groq, OpenRouter, Google AI Studi

## 星数曲线

```mermaid
xychart-beta
    title "truehot/LMLocal 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-12-04 36 → 2027-01-02 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `bd18e61807da` · [字段定义](../../DATASET.md)*
