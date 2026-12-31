# microsoft/semantic-kernel

⭐ 28,926 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/microsoft/semantic-kernel) · [官网](https://aka.ms/semantic-kernel) · 组织维护

**给开发者用的模型无关 LLM Agent 编排 SDK**

Semantic Kernel 是微软维护的模型无关 SDK，提供 Python、.NET、Java 三种语言包，用于构建、编排和部署 AI Agent 与多 Agent 系统。关键机制包括：插件/工具接入（原生函数、prompt 模板、OpenAPI、MCP）、多 Agent 协作编排、向量数据库集成与多模态输入处理。README 声明该框架已由 Microsoft Agent Framework 作为其继任者承接，并附迁移指引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.7 天,年发版 39,404 位贡献者
- 涨星:近 1 天 **+2**(自 20261016 起算)
- 安装:pypi 包 `semantic-kernel` 月下载 300,767
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP / OLLAMA

## 能力要点

- 提供 Python/.NET/Java 三语言 SDK 与 100+ 示例
- 内置 OpenAI、Azure OpenAI、Hugging Face、NVIDIA 等模型连接
- 通过 Ollama、LMStudio、ONNX 支持本地模型部署
- 插件机制覆盖原生函数、prompt 模板、OpenAPI 与 MCP

## 适用场景

- 在企业应用中接入多种 LLM 构建聊天助手
- 编排多个专职 Agent 协作完成复杂工作流
- 将自有代码函数以插件形式暴露给模型调用
- 在本地环境用 Ollama/ONNX 运行模型驱动 Agent

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: Semantic Kernel is a model-agnostic SDK that empowers developers to build, orchestrate, and deploy AI agents and mu
> L29: - **Agent Framework**: Build modular AI agents with access to tools/plugins, memory, and planning capabilities

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/semantic-kernel 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 28810 --> 28937
    line [28820, 28826, 28832, 28835, 28840, 28844, 28853, 28864, 28866, 28872, 28874, 28875, 28881, 28882, 28889, 28897, 28899, 28896, 28902, 28905, 28907, 28911, 28916, 28917, 28920, 28927, 28926]
```

2026-12-02 28,820 → 2026-12-31 28,926（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `aa390a188433` · [字段定义](../../DATASET.md)*
