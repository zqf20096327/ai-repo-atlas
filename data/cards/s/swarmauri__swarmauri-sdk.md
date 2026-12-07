# swarmauri/swarmauri-sdk

⭐ 107 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/swarmauri/swarmauri-sdk) · [官网](https://swarmauri.com) · 组织维护

**面向开发者的模块化 Python SDK：组合 agent、LLM、向量库等组件**

由多个可独立安装的分发包组成的 monorepo SDK：swarmauri_core 提供接口契约，swarmauri_base 提供基类与组件注册，swarmauri_standard 提供标准组件，社区与插件包提供向量库、嵌入模型、解析器、签名、密钥管理、计费等组件族集成。应用通过命名空间导入与入口点发现已安装组件，自行负责提供商选择、凭据与部署。支持 Python 3.10–3.14，通过 uv/pip/poetry 安装。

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

- 接口与实现分离的命名空间包架构，组件通过入口点动态注册发现
- 组件族覆盖 agents、LLM、embeddings、parsers、vector stores、signing、billing 等
- 分发包可独立安装（如 swarmauri_vectorstore_pinecone、swarmauri_signing_ed25519）
- 支持 Python 3.10 至 3.14

## 适用场景

- 为 agent 应用组合多种 LLM、向量库与工具组件而不绑定单一提供商
- 按 swarmauri_core 契约开发自定义组件并以插件包形式分发
- 需要签名、密钥管理或计费等基础设施组件的项目集成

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
    x-axis ["2026-11-07", "2026-11-08", "2026-11-21", "2026-11-26", "2026-12-07"]
    y-axis "stars" 103 --> 108
    line [104, 105, 106, 107, 107]
```

2026-11-07 104 → 2026-12-07 107（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `dfedafa36c51` · [字段定义](../../DATASET.md)*
