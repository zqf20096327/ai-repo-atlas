# Oaklight/toolregistry

⭐ 67 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Oaklight/toolregistry) · [官网](https://toolregistry.readthedocs.io) · 个人维护 · 中文 README

**为函数调用型 LLM 提供跨协议统一的工具注册与执行库**

一个协议无关的 Python 工具管理库，用于函数调用型 LLM 应用：通过统一接口注册来自原生 Python 函数/类、MCP 服务器、OpenAPI 规范、LangChain 工具的条目，并生成 OpenAI、Anthropic、Gemini 多家格式的工具 schema。提供线程/进程池并发执行、按工具的超时与并发控制、基于标签的权限策略（READ_ONLY/DESTRUCTIVE/NETWORK 等 allow/deny/ask 规则）以及 JSONC/YAML 声明式配置。核心零额外依赖（仅 pydantic 与 llm-rosetta），生态分核心库、server 适配器与即用工具集三个包，并有 arXiv 论文支撑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口注册 Python/MCP/OpenAPI/LangChain 四类工具来源
- 生成 OpenAI、Anthropic、Gemini 多 provider 工具 schema
- 标签权限系统与线程/进程池并发执行（含超时控制）
- 核心库仅依赖 pydantic 与 llm-rosetta，HTTP/YAML/JSON Schema 均内置

## 适用场景

- 为 agent 应用统一管理来自不同协议的工具
- 同一套工具定义适配多家 LLM 的函数调用格式
- 通过权限标签控制工具的只读/网络/破坏性调用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: A protocol-agnostic tool management library for function-calling LLMs.
> L34: - **Protocol-agnostic** — register tools from native Python functions/classes, MCP servers, OpenAPI specs, or LangC
> L35: - **Multi-provider schemas** — generate tool schemas for OpenAI, Anthropic, and Gemini via llm-rosetta

## 星数曲线

```mermaid
xychart-beta
    title "Oaklight/toolregistry 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-25"]
    y-axis "stars" 65 --> 69
    line [67, 66, 67, 68, 67, 67]
```

2026-11-26 67 → 2026-12-25 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1a7258f105cd` · [字段定义](../../DATASET.md)*
