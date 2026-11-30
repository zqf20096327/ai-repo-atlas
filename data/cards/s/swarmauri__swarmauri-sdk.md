# swarmauri/swarmauri-sdk

⭐ 107 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/swarmauri/swarmauri-sdk) · [官网](https://swarmauri.com) · 组织维护

**面向开发者的模块化 Python SDK，用于组装 AI agent 与组件系统**

Swarmauri 是一个以 monorepo 形式发布的 Python SDK：由命名空间包（swarmauri）、接口契约包（swarmauri_core）、基类包（swarmauri_base）和标准组件包（swarmauri_standard）等独立可安装的分发组成，覆盖 agents、chains、embeddings、LLM、parsers、tools、vector stores、签名、密钥管理、billing 等组件族。组件契约与实现分离，通过 Pydantic 基类与插件注册机制做动态组件发现，安装方通过 pip/uv/poetry 按需选择聚焦包。SDK 本身不负责 provider 凭据与部署，由应用代码自行持有。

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

- 接口与实现分离的命名空间包架构（core/base/standard 分层）
- 组件族覆盖 agents、LLM、embeddings、vector stores、parsers、tools、signing 等
- 通过 pyproject.toml 入口点实现插件注册与命名空间发现
- 支持 Python 3.10–3.14

## 适用场景

- 在应用中按需组合安装 agent、工具、向量库等组件而无需绑定单一 provider 包
- 基于 swarmauri_core 接口开发自定义组件并通过入口点注册为插件
- 为特定 provider 安装聚焦的社区或插件分发包

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L25: Swarmauri is a composable intelligence infrastructure SDK for building typed, pluggable Python systems. The reposit
> L42: - Component families for agents, chains, conversations, documents, embeddings, LLMs, parsers, prompts, schema conve
> L47: Application code owns provider selection, credentials, and deployment. The SDK supplies interfaces, reusable implem

## 星数曲线

```mermaid
xychart-beta
    title "swarmauri/swarmauri-sdk 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-21", "2026-11-26", "2026-11-30"]
    y-axis "stars" 103 --> 108
    line [104, 105, 106, 107, 107]
```

2026-10-28 104 → 2026-11-30 107（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `0a4aeba39094` · [字段定义](../../DATASET.md)*
