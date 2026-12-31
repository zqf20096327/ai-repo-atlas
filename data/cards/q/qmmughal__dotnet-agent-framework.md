# qmmughal/dotnet-agent-framework

⭐ 13 · C# · MIT · 推送 2026-11-24 · [GitHub](https://github.com/qmmughal/dotnet-agent-framework) · 个人维护

**面向 .NET 开发者的 C# 多智能体编排框架**

为 .NET 8/9 生态提供的多智能体编排框架：以 Role/Goal/Backstory 抽象定义智能体，通过 ITool 接口赋予工具，用 SequentialWorkflow 链式串联传递上下文与状态；内置 IVectorStore 接口与 InMemoryVectorStore 示例支持 RAG，通过 ILlmProvider 接口切换 LLM 后端。包含 Core、Memory、Orchestration、Providers.OpenAI 四个 NuGet 库项目及一个示例控制台工程，经 GitHub Actions 以 v* 标签打包发布到 nuget.org。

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

- SequentialWorkflow 串联智能体并传递上下文、记忆与状态
- ILlmProvider 接口切换 OpenAI/Semantic Kernel/本地 Ollama 后端
- 内置 IVectorStore 接口与 InMemoryVectorStore 示例支持 RAG
- 四个库项目以 NuGet 包形式发布

## 适用场景

- 在 .NET 企业系统中用 C# 构建自主智能体
- 为智能体挂载搜索、API、数据库等工具
- 编排多智能体 RAG 工作流

## 场景标签

`Agent 框架` `多智能体` `RAG` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6: A lightweight, enterprise-ready multi-agent orchestration framework designed for the .NET ecosystem.
> L8: Python-centric tools like CrewAI or LangChain are great, but many enterprise systems run on .NET. This framework fil
> L15: - **LLM Agnostic**: The `ILlmProvider` interface makes it trivial to swap backends (OpenAI, Semantic Kernel, local 

## 星数曲线

```mermaid
xychart-beta
    title "qmmughal/dotnet-agent-framework 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-27", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2b0385e4f90f` · [字段定义](../../DATASET.md)*
