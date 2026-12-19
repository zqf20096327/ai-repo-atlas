# swarmauri/swarmauri-sdk

⭐ 106 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/swarmauri/swarmauri-sdk) · [官网](https://swarmauri.com) · 组织维护

**构建 AI agent 与 LLM 应用的模块化 Python SDK**

Swarmauri 是一个 monorepo 形式的 Python SDK，将组件契约与实现分离：swarmauri_core 提供接口，swarmauri_base 提供 Pydantic 基类与动态组件注册，swarmauri_standard 提供第一方标准组件，另有可独立安装的社区与插件包，覆盖 agents、LLM、embeddings、parsers、vector stores、signing、key providers、transports、middleware、billing 等组件族。通过命名空间导入与 entry point 声明实现插件发现。面向需要组合多种组件构建 Python 应用的开发者，本身不代管凭证与部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接口契约与实现分离的命名空间包架构（swarmauri_core / swarmauri_base / swarmauri_standard）
- 组件族覆盖 agents、LLM、embeddings、parsers、vector stores、signing、billing 等
- 通过 pyproject entry points 声明实现插件发现与组件注册
- 支持 Python 3.11–3.15，提供 uv/pip/poetry 安装方式

## 适用场景

- 组合 agent、工具与 vector store 构建类型化的 Python AI 应用
- 为特定 provider 编写可插拔的组件包并接入命名空间发现
- 按需安装单一组件族以保持依赖精简

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L25: Swarmauri is a composable intelligence infrastructure SDK for building typed, pluggable Python systems. The reposit
> L29: Swarmauri separates component contracts from implementations so applications can compose agents, tools, models, par
> L42: - Component families for agents, chains, conversations, documents, embeddings, LLMs, parsers, prompts, schema conve

## 星数曲线

```mermaid
xychart-beta
    title "swarmauri/swarmauri-sdk 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-13", "2026-12-19"]
    y-axis "stars" 104 --> 108
    line [105, 106, 107, 106, 106]
```

2026-11-20 105 → 2026-12-19 106（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e218bd21e745` · [字段定义](../../DATASET.md)*
