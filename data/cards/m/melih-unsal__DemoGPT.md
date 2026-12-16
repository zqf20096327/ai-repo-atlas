# melih-unsal/DemoGPT

⭐ 1,907 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/melih-unsal/DemoGPT) · 个人维护 · 中文 README

**从提示词生成 LangChain 应用的 Python 库，含 Agent 工具库**

DemoGPT 是一个开源 Python 包：用户给出指令后，通过规划、任务创建、代码片段生成与最终代码组装四个阶段自动生成 LangChain 代码，并输出可交互的 Streamlit 应用。同时提供 DemoGPT AgentHub 库，包含 ToolCallingAgent 与 ReactAgent 两类 agent、10 余个内置工具（Tavily 搜索、天气、维基、Arxiv、YOLO 等）及 BaseRAG 检索增强模块。安装后以 demogpt 命令或 Python 库形式使用；生成过程依赖 OpenAI API key，面向 LLM 应用开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从用户指令自动生成 LangChain 代码并组装为 Streamlit 应用
- AgentHub 提供 ToolCallingAgent/ReactAgent 与 10+ 内置工具
- BaseRAG 模块支持接入多种向量存储做检索增强
- 支持任意满足代码生成性能标准的 LLM 模型

## 适用场景

- 用自然语言指令快速生成 Streamlit 形式的 LLM 应用
- 用 AgentHub 自定义工具构建工具调用 agent
- 为 agent 添加 RAG 文档问答能力

## 场景标签

`Agent 框架` `代码生成` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5:  ⚡ Everything you need to create an LLM Agent is here. Access a comprehensive suite of tools, prompts, frameworks, a
> L287: At the heart of DemoGPT, the capabilities of GPT-3.5-turbo come to life, driving the automatic generation of LangC
> L291: 1. **Planning:** DemoGPT starts by generating a plan from the user's instruction.

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/DemoGPT 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1903 --> 1909
    line [1908, 1907, 1906, 1905, 1906, 1905, 1904, 1906, 1907, 1906, 1907, 1907]
```

2026-11-17 1,908 → 2026-12-16 1,907（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `a5ad421ecf4f` · [字段定义](../../DATASET.md)*
