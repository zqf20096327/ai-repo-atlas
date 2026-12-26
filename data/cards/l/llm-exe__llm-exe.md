# llm-exe/llm-exe

⭐ 139 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/llm-exe/llm-exe) · [官网](https://llm-exe.com) · 个人维护

**TypeScript 库：简化 LLM 应用的构建与维护**

面向 JavaScript/TypeScript 开发者的 LLM 应用构建库：将提示模板、LLM 调用与解析器绑定为带类型的 executor 异步函数，提供 Handlebars 提示模板、内置与自定义解析器（JSON/数字/布尔/列表）、跨提供商模型调用（OpenAI/Anthropic/xAI/Google/AWS Bedrock/Ollama/DeepSeek）、会话状态管理与成功/错误事件钩子，并支持函数调用。通过 npm 安装，ESM 优先且兼容 CommonJS，提供无网络调用的 mock 模型用于测试。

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

- executor 将提示、LLM 与解析器绑定为类型化异步函数
- 内置解析器将 LLM 文本回复转为类型化值（JSON/数字/布尔等）
- 不改变代码即可切换多个提供商的 LLM
- 提供无需网络调用的 mock 模型与输入校验

## 适用场景

- 在 TypeScript 项目中以类型安全方式调用 LLM
- 构建需要解析结构化 LLM 输出的应用
- 在不修改代码的前提下切换模型提供商

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: A package that provides simplified base components to make building and maintaining LLM-powered applications easier.
> L9: - Write functions powered by LLMs with easy-to-use building blocks.
> L47: An **executor** binds a prompt, an LLM, and a parser into one typed async function that you call with `.execute(inp

## 星数曲线

```mermaid
xychart-beta
    title "llm-exe/llm-exe 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 137 --> 140
    line [138, 139, 139]
```

2026-11-27 138 → 2026-12-26 139（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4a2ab57cd2d4` · [字段定义](../../DATASET.md)*
