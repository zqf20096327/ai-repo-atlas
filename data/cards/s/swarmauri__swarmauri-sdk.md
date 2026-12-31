# swarmauri/swarmauri-sdk

⭐ 106 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/swarmauri/swarmauri-sdk) · [官网](https://swarmauri.com) · 组织维护

**给 Python 开发者的模块化 AI agent/LLM 组件 SDK**

以 namespace package 组织的 Python SDK monorepo：将接口契约（swarmauri_core）、基类与组件注册（swarmauri_base）与具体实现分离，组件家族覆盖 agents、LLM、embeddings、parsers、tools、vector stores、signing、key providers、billing、storage 等，各发行包可独立安装并通过入口点被插件发现机制解析。支持 Python 3.11–3.15，通过 uv/pip/Poetry 安装；应用代码自行负责 provider 凭据与部署。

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

- 接口契约与实现分离的 namespace package 架构（swarmauri_core/swarmauri_base）
- 组件家族覆盖 agents、LLM、embeddings、parsers、tools、vector stores、billing 等
- 基于 pyproject 入口点的插件发现与注册表机制
- Python 3.11–3.15 支持，uv/pip/Poetry 安装

## 适用场景

- 组合可插拔的 agent、工具与向量存储组件构建应用
- 基于 core 接口和 base 基类编写自定义组件包
- 按需安装单一组件家族包以聚焦依赖

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L25: Swarmauri is a composable intelligence infrastructure SDK for building typed, pluggable Python systems. The reposit
> L29: Swarmauri separates component contracts from implementations so applications can compose agents, tools, models, par
> L42: - Component families for agents, chains, conversations, documents, embeddings, LLMs, parsers, prompts, schema conve

## 星数曲线

```mermaid
xychart-beta
    title "swarmauri/swarmauri-sdk 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-31"]
    y-axis "stars" 105 --> 108
    line [107, 106, 106]
```

2026-12-02 107 → 2026-12-31 106（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8ad53d494038` · [字段定义](../../DATASET.md)*
