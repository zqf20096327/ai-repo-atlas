# llm-exe/llm-exe

⭐ 140 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/llm-exe/llm-exe) · [官网](https://llm-exe.com) · 组织维护

**构建 LLM 应用的 TypeScript 基础组件库**

面向 JavaScript/TypeScript 开发者的 LLM 应用构建库，核心机制是把 prompt 模板、LLM 调用与解析器绑定为带类型的 executor 异步函数。提供 Handlebars prompt 模板（含类型校验）、内置与自定义解析器（JSON/数字/布尔/列表等，支持 schema 校验）、跨 provider 调用（更换 provider 无需改代码）、会话状态管理及 onSuccess/onError/onComplete 钩子。ESM 优先，兼容 CommonJS，经 npm 安装，文档在独立站点 llm-exe.com，另有 v2 到 v3 迁移指南。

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

- executor 将 prompt、LLM、parser 绑定为单一类型化异步函数
- Handlebars prompt 模板与类型化输入校验（validateInput 严格模式）
- 内置及自定义解析器，将 LLM 文本回复转为类型化值
- 无 key 演示模式 openai.chat-mock.v1，不发起网络调用

## 适用场景

- 用 TypeScript 构建输出带 schema 校验的 LLM 函数
- 在不改业务代码的前提下切换不同模型 provider
- 管理多轮对话的历史与结构化状态
- 为 LLM 调用添加日志与指标钩子

## 场景标签

`提示工程` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: A package that provides simplified base components to make building and maintaining LLM-powered applications easier.
> L14: - Call LLMs from different providers without changing your code. (OpenAI/Anthropic/xAI/Google/AWS Bedrock/Ollama/De
> L47: An **executor** binds a prompt, an LLM, and a parser into one typed async function that you call with `.execute(inp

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6f5d13902747` · [字段定义](../../DATASET.md)*
