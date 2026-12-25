# lsoft/FreeAIr

⭐ 33 · C# · MIT · 推送 2026-12-13 · [GitHub](https://github.com/lsoft/FreeAIr) · [官网](https://github.com/lsoft/FreeAIr) · 个人维护

**给 Visual Studio 用户提供免费接入任意 LLM 的扩展**

FreeAIr 是 Visual Studio 2022/2026 的扩展，通过 OpenAI 兼容 API 或 Anthropic 官方 API 接入任意 LLM，含本地模型。功能包括工具窗口与光标处浮动聊天（自动裁剪旧轮次以适配上下文窗口）、4 种语音输入后端、自然语言代码搜索（RAG）、代码解释/注释/整行补全/提交信息生成/单元测试生成/构建错误修复，支持 MCP 服务器并内置一个 VS MCP 服务器。需安装 .NET 9 运行时，通过 Marketplace 安装，Agent 以 endpoint+token+模型+系统提示词组合定义。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI 兼容 API 与 Anthropic 官方 API，含本地推理服务器
- 内置 VS MCP 服务器，支持接入外部 MCP 服务器与工具
- 自然语言代码搜索（RAG）与 Natural Language Outlines 索引
- 思考模型推理过程以可折叠 think 块展示，按服务器返回字段适配

## 适用场景

- 在 Visual Studio 中通过对话解释、注释、补全与生成代码
- 使用本地 LLM 处理受许可限制不能发往远程的代码
- 用自然语言在代码库中检索
- 生成提交信息与单元测试、修复构建错误

## 场景标签

`代码生成` `RAG` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L11: FreeAIr is a Visual Studio extension which allows you to interact with any LLM which have OpenAI-compatible API, or
> L53: - Works in Visual Studio 2022 (17.14 and above) and Visual Studio 2026.

## 星数曲线

```mermaid
xychart-beta
    title "lsoft/FreeAIr 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-14", "2026-12-25"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-26 31 → 2026-12-25 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a4c59037f8f1` · [字段定义](../../DATASET.md)*
