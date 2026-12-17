# vsingh9076/AI-Agents

⭐ 37 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/vsingh9076/AI-Agents) · 个人维护

**AI Agents 博客系列的配套教程代码**

Medium 上 AI Agents 系列文章的配套代码库，按部分组织为独立文件夹，主题覆盖 agent 定义、框架、架构、多智能体系统、记忆、agentic RAG 与 MCP。目前仅 Part 2 提供完整代码：一个纯 Python、无 agent 框架的 tool-using agent，模型读取工具描述并以 JSON 选择工具（计算器与字符串反转两个工具）。默认通过本地 Ollama 运行 llama3，无需 API key，也可切换为 OpenAI 模型。面向跟随教程学习的读者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Python 无框架实现的 tool-using agent（Part 2）
- 默认经 Ollama 本地运行 llama3，无需 API key
- 可切换 OpenAI 模型（.env 配置）
- 系列主题覆盖多智能体、agentic RAG 与 MCP

## 适用场景

- 跟随博客系列学习 agent 的基础实现方式
- 本地运行一个不依赖 API key 的最小 agent 示例
- 查阅多智能体与 agentic RAG 的代码组织结构

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Code for my **AI Agents** series on Medium, which goes from what an agent is to multi-agent systems, memory, agentic
> L25: `build-agent-from-scratch` is a tool-using agent written in plain Python, with no agent framework. The model reads 
> L27: By default it runs on a local model through Ollama, so you don't need an API key. It can also use OpenAI models.

## 星数曲线

```mermaid
xychart-beta
    title "vsingh9076/AI-Agents 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-17"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-12-13 37 → 2026-12-17 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ef0a6f510046` · [字段定义](../../DATASET.md)*
