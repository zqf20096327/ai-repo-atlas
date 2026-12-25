# paulrobello/par_ai_core

⭐ 19 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/paulrobello/par_ai_core) · 个人维护

**基于 LangChain 的 LLM 接入 Python 库：统一配置多家模型提供商**

构建在 LangChain 之上的 Python 库，为 LLM 集成提供工具、辅助函数与封装：统一接口配置多种提供商（OpenAI、Anthropic、Ollama、Groq 等）、支持同步/异步调用、收集文件作为提示上下文、格式化输出（JSON/CSV/表格）、可选的调用成本追踪与工具调用处理。通过 pip/uv 安装，使用可选 extras 只装所需后端，未安装的后端抛出 ImportError 提示对应 extra。按 MIT 许可发布，支持 Linux/macOS/Windows 与 x86-64/ARM/Apple Silicon。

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

- 统一接口配置多种 LLM 提供商与模型
- 同步/异步调用、工具调用处理
- 上下文收集、输出格式化、成本追踪等辅助工具
- pip 可选 extras 按需安装后端

## 适用场景

- 在 Python 应用中快速接入多家 LLM 提供商
- 统一管理项目中的 LLM 配置与环境变量
- 追踪 LLM 调用成本并格式化模型输出

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: Par AI Core is a Python library that provides a set of tools, helpers, and wrappers built on top of LangChain.
> L37: * **Simplified LLM Configuration:** Easily configure and manage different LLM providers (OpenAI, Anthropic, etc.) a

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b1c0fc329694` · [字段定义](../../DATASET.md)*
