# paulrobello/par_ai_core

⭐ 19 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/paulrobello/par_ai_core) · 个人维护

**给 AI 应用开发者的 LLM 接入与工具化 Python 库**

基于 LangChain 之上构建的 Python 库，提供统一的 LLM 提供商配置接口、同步/异步调用、提示词上下文文件收集、输出格式化（JSON/CSV/表格）、可选的调用成本追踪（LiteLLM）以及工具调用处理。支持十余家提供商的 API key 环境变量配置，Ollama/LlamaCpp/LiteLLM 无需 key。通过可选 extras（openai/anthropic/web/search/pricing/all）按需安装后端，未安装的功能抛出 ImportError 并指明所需 extra。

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

- 统一接口配置多提供商 LLM，含默认模型表与 OpenAI 兼容端点扩展
- 同步/异步调用、工具调用处理、多格式输出工具
- 可选 extras 按需安装后端，覆盖 Playwright 网页抓取与多种搜索 API
- 可选 LiteLLM 成本追踪与 Langsmith 追踪

## 适用场景

- 快速搭建调用多家 LLM 的 Python 应用原型
- 在项目中统一管理多个提供商的 API key 与模型配置
- 为 LLM 提示词收集本地文件上下文并格式化输出
- 追踪和展示 LLM 调用成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: Par AI Core is a Python library that provides a set of tools, helpers, and wrappers built on top of LangChain.
> L37: * **Simplified LLM Configuration:** Easily configure and manage different LLM providers (OpenAI, Anthropic, etc.) a
> L55: pip install par_ai_core

## 星数曲线

```mermaid
xychart-beta
    title "paulrobello/par_ai_core 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-26 18 → 2026-12-25 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b6de6262811e` · [字段定义](../../DATASET.md)*
