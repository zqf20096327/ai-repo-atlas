# NewLifeX/NewLife.AI

⭐ 25 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/NewLifeX/NewLife.AI) · 组织维护 · 中文 README

**.NET 统一接入 46 家大模型的基础库与 AI 网关**

面向 .NET 生态的开源 AI 基础库，通过统一 IChatClient 接口封装 46 家 LLM 提供商（9 个独立协议客户端 + 37 个 OpenAI 兼容适配器），提供函数调用、MCP 双向支持、流式输出、多模态、多 Agent 与记忆提取等能力。附带基于 ASP.NET Core 的 ChatAI Web 聊天应用与多协议 AI 网关（OpenAI/Anthropic/Gemini 路由、AppKey 多租户、429 退避重试），并有一个 VS Code 扩展将多家模型接入 Copilot Chat。以 NuGet 包发布，支持 net45 至 net11.0 与 NativeAOT。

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

- 统一 IChatClient 接口封装 46 家提供商，6 种协议一行代码切换
- 双向 MCP：客户端连接外部 MCP Server，Server 将本地工具暴露为 MCP 服务
- 内置 AI 网关：OpenAI/Anthropic/Gemini 多协议路由、AppKey 多租户、429 指数退避重试
- 对话记忆演化与知识蒸馏：自动提取结构化记忆并构建向量知识库

## 适用场景

- 在 .NET 项目中一行代码接入并切换多家大模型
- 搭建多模型聊天前端与统一 AI 网关供第三方系统调用
- 通过函数调用与多 Agent 组合构建工具型应用
- 在 VS Code Copilot Chat 中使用自有 API Key 接入多家模型并追踪用量成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L22: **NewLife.AI** is an open-source AI foundation library for the .NET ecosystem, providing a unified `IChatClient` in
> L32: - **46 AI Providers, 6 Protocols**: OpenAI / Anthropic / Gemini / Tongyi DashScope / Ollama / AWS Bedrock — switch 
> L38: - **Unified AI Gateway**: Compatible with OpenAI / Anthropic / Gemini protocols; snake_case/camelCase auto-adaptati

## 星数曲线

```mermaid
xychart-beta
    title "NewLifeX/NewLife.AI 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-10", "2026-12-16", "2026-12-23"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 25]
```

2026-11-24 22 → 2026-12-23 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eee2fc06d685` · [字段定义](../../DATASET.md)*
