# ericmjl/llamabot

⭐ 183 · Python · 推送 2026-12-07 · [GitHub](https://github.com/ericmjl/llamabot) · [官网](https://ericmjl.github.io/llamabot/) · 个人维护

**面向 Python 开发者的 LLM 类接口库**

LlamaBot 为 Python 开发者提供类封装的 LLM 接口，用于在 Jupyter notebook 中实验及构建使用 LLM 的 Python 应用。支持 LiteLLM 所兼容的全部模型，提供 SimpleBot（无状态调用）、ChatMemory（对话记忆）、ToolBot（单轮函数调用）、QueryBot（文档查询）、StructuredBot（Pydantic 校验输出）、ImageBot（图像生成）等组件，并以 pip 包形式分发，要求 Python 3.13/3.14。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 SimpleBot/QueryBot/StructuredBot/ToolBot/ImageBot 等类接口
- 支持 LiteLLM 兼容的全部模型，可接 Ollama、LMStudio 本地模型及 OpenAI、Mistral API
- StructuredBot 强制 Pydantic 模式校验并自动重试
- Experiment 上下文管理器在本地记录提示实验日志

## 适用场景

- 在 Jupyter notebook 中做 prompt 实验
- 给 Python 应用加 LLM 调用能力
- 用 QueryBot 对文档集合做检索问答
- 从非结构化文本提取符合模式的结构化输出

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: LlamaBot implements a Pythonic interface to LLMs,
> L5: and build Python apps that utilize LLMs.
> L6: All models supported by LiteLLM are supported by LlamaBot.

## 星数曲线

```mermaid
xychart-beta
    title "ericmjl/llamabot 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 182 --> 184
    line [183, 183]
```

2026-11-08 183 → 2026-12-08 183（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6b9e3cfdcc07` · [字段定义](../../DATASET.md)*
