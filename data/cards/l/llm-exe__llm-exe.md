# llm-exe/llm-exe

⭐ 139 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/llm-exe/llm-exe) · [官网](https://llm-exe.com) · 组织维护

**构建 LLM 应用的 JS/TS 基础组件库**

面向 JavaScript/TypeScript 开发者的构建组件库，提供 useLlm 调用多提供商模型、基于 Handlebars 的类型化提示模板、将 LLM 文本回复解析为 JSON/数字/布尔等类型值的解析器，以及 LLM 执行器、状态管理与成功/错误事件钩子。通过统一接口在不修改代码的情况下切换 OpenAI、Anthropic、xAI、Google、AWS Bedrock、Ollama、DeepSeek 等提供商的模型，另提供无需 API key 的 mock 模式便于测试。通过 npm 安装，ESM 优先，兼容 CommonJS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口调用多家提供商模型而无需改动代码（OpenAI/Anthropic/xAI/Google/AWS Bedrock/Ollama/DeepSeek）
- Handlebars 提示模板支持类型检查与 strict 输入校验
- 内置解析器将 LLM 回复转为类型化值（JSON/数字/布尔/列表等），支持自定义解析器
- 无需 API key 的 chat-mock 模式，便于本地测试

## 适用场景

- 在 TypeScript 项目中以类型安全方式构建 LLM 驱动的函数
- 在不改代码的前提下切换不同 LLM 提供商
- 解析并校验 LLM 的结构化输出
- 无 key 环境下用 mock 模式开发测试提示逻辑

## 场景标签

 · 领域:LLM 应用开发框架

## 证据(README 行号)

> L7: A package that provides simplified base components to make building and maintaining LLM-powered applications easier.
> L9: - Write functions powered by LLMs with easy-to-use building blocks.
> L14: - Call LLMs from different providers without changing your code. (OpenAI/Anthropic/xAI/Google/AWS Bedrock/Ollama/De

## 星数曲线

```mermaid
xychart-beta
    title "llm-exe/llm-exe 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-16", "2026-12-18"]
    y-axis "stars" 137 --> 140
    line [138, 139, 139]
```

2026-11-19 138 → 2026-12-18 139（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8133484e11e7` · [字段定义](../../DATASET.md)*
