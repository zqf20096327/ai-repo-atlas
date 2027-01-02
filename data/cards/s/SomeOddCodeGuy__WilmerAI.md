# SomeOddCodeGuy/WilmerAI

⭐ 835 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/SomeOddCodeGuy/WilmerAI) · 个人维护

**给本地 LLM 用户的语义路由与多模型工作流编排中间件**

WilmerAI 位于前端应用与 LLM 推理 API 之间，提供 OpenAI/Ollama 兼容端点，将用户提示词按整段对话上下文路由到自定义工作流；工作流以 JSON 节点序列定义，每个节点可调用不同 LLM 端点或工具，支持条件分支、多次迭代调用、结构化输出与记忆机制（摘要、向量存储）。定位为个人研究项目，目标读者是在家折腾本地 LLM 的用户，明确声明可能有 bug 与破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于整段对话历史的上下文语义路由与工作流内 if/then 分支
- JSON 节点式工作流引擎，节点可异构接入多个 LLM 端点与工具
- 可配置记忆机制：时间线摘要、滚动摘要、向量存储、状态文档
- 暴露 OpenAI 与 Ollama 兼容 API，前端无需修改即可接入

## 适用场景

- 把提示词自动路由到编码/事实/创意等不同专用模型工作流
- 让多台旧电脑上的小模型协同完成一次请求
- 自动化软件开发中重复的追问迭代步骤

## 场景标签

`工作流自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L29: This project sits in the middle of an LLM inference engine and whatever frontend you are using (chat app, agentic
> L173:  WilmerAI's "front door." It exposes OpenAI- and Ollama-compatible API endpoints, allowing you to connect your exi
> L187:  WilmerAI's "back door." It connects to various LLM backends (OpenAI, Ollama, KoboldCpp) using a simple

## 星数曲线

```mermaid
xychart-beta
    title "SomeOddCodeGuy/WilmerAI 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-19", "2027-01-02"]
    y-axis "stars" 832 --> 835
    line [833, 834, 834]
```

2026-12-04 833 → 2027-01-02 834（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `20a89434d7f6` · [字段定义](../../DATASET.md)*
