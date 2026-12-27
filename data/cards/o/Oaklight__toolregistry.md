# Oaklight/toolregistry

⭐ 66 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Oaklight/toolregistry) · [官网](https://toolregistry.readthedocs.io) · 个人维护 · 中文 README

**函数调用 LLM 的协议无关工具注册与管理库**

Python 库，为 function-calling LLM 提供统一的工具注册、schema 生成与执行层：可从原生 Python 函数/类、MCP 服务器、OpenAPI 规范、LangChain 工具注册工具，并生成 OpenAI、Anthropic、Gemini 三种格式的工具 schema。核心运行时依赖仅 pydantic 与 llm-rosetta，支持线程/进程池并发执行（含每工具超时与并发控制）、基于标签的权限策略（READ_ONLY/DESTRUCTIVE 等）。生态含 toolregistry-server（OpenAPI/MCP 服务端适配）与 toolregistry-hub（预置工具集）两个配套包。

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

- 统一接口注册 Python 函数、MCP、OpenAPI、LangChain 四类工具源
- 生成 OpenAI/Anthropic/Gemini 三种工具 schema（经 llm-rosetta）
- 线程/进程池并发执行，每工具超时与并发控制
- 基于标签的权限策略与 JSONC/YAML 声明式配置

## 适用场景

- 为多 provider 的 agent 应用统一管理函数工具
- 将本地 MCP/OpenAPI 工具暴露给不同 LLM provider
- 按权限标签控制 agent 可调用的工具范围

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: A protocol-agnostic tool management library for function-calling LLMs.
> L34: - **Protocol-agnostic** — register tools from native Python functions/classes, MCP servers, OpenAPI specs, or LangC
> L35: - **Multi-provider schemas** — generate tool schemas for OpenAI, Anthropic, and Gemini via llm-rosetta

## 星数曲线

```mermaid
xychart-beta
    title "Oaklight/toolregistry 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-26", "2026-12-27"]
    y-axis "stars" 65 --> 69
    line [67, 66, 67, 68, 67, 66, 66]
```

2026-11-28 67 → 2026-12-27 66（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d226a0aa7b7e` · [字段定义](../../DATASET.md)*
