# llm-exe/llm-exe

⭐ 139 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/llm-exe/llm-exe) · [官网](https://llm-exe.com) · 个人维护

**TypeScript/JS 库：简化 LLM 应用的构建与维护**

llm-exe 是一个纯 JavaScript/TypeScript 包，提供将提示词、LLM 与解析器绑定为带类型的异步执行器（executor）的基础组件：用 Handlebars 编写提示模板，通过内置/自定义解析器把 LLM 文本回复转为 JSON、数字、布尔等类型化值，并提供状态管理、对话历史与 onSuccess/onError/onComplete 事件钩子。可在不改动代码的情况下调用多家服务商的模型，另提供无需 API key 的本地 mock 模型用于测试。ESM 优先，兼容 CommonJS，通过 npm 安装。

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

- executor 将 prompt、LLM、parser 绑定为带类型的异步函数
- 内置 JSON/数字/布尔等解析器，支持 schema 校验与自定义解析器
- 多服务商 LLM 调用接口，无需改代码即可切换模型
- 提供无网络调用的 chat-mock 模型与 mockResponse 选项

## 适用场景

- 在 TypeScript 项目中构建类型安全的 LLM 调用函数
- 对 LLM 文本回复做结构化解析与 schema 校验
- 跨多家模型服务商切换而不改动业务代码
- 用 mock 模型离线测试提示与解析逻辑

## 场景标签

 · 领域:LLM 基础设施/开发框架

## 证据(README 行号)

> L7: A package that provides simplified base components to make building and maintaining LLM-powered applications easier.
> L9: - Write functions powered by LLMs with easy-to-use building blocks.
> L14: - Call LLMs from different providers without changing your code. (OpenAI/Anthropic/xAI/Google/AWS Bedrock/Ollama/De

## 星数曲线

```mermaid
xychart-beta
    title "llm-exe/llm-exe 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-02"]
    y-axis "stars" 137 --> 140
    line [138, 139, 139]
```

2026-12-04 138 → 2027-01-02 139（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a0366ee0888f` · [字段定义](../../DATASET.md)*
