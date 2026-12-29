# HiveForensics-AI/knolo-core

⭐ 1,424 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/HiveForensics-AI/knolo-core) · [官网](https://knolo.org) · 组织维护

**AI agent 间知识共享框架：打包可验证 Knowledge Image 并溯源**

面向 agent 的知识共享基础设施：将知识打包为可移植、可校验的 Knowledge Image，按摘要（digest）固定，经 MCP 在本地挂载，并通过凭证（receipt）与状态根证明检索时使用了哪些证据。V6 的 KAR 在声明计划下检索最小证据集，配合可提交证据图；V4 制品可确定性迁移。不调用模型、不运行 agent，存储/验证/检索/策略分离，host 拥有模型与网络。提供 TypeScript 核心、Rust 验证、Python 包、CLI 与多个集成包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Knowledge Image 可挂载、校验、跨运行时比较，本地优先、无需向量库
- KAR 最小证据集检索与可复放的评估凭证
- 确定性 CBOR 编码与 domain-separated SHA-256 根，Rust/TS 共享 golden vectors
- 提供 LangChain、LlamaIndex、Python、MCP server 等集成包

## 适用场景

- 让一个 agent 打包知识库供另一个 agent 在本机挂载查询
- 为 agent 回答保留证据来源与可验证凭证
- 将 V1–V4 旧知识制品确定性地迁移到 V5 镜像

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: Knolo is the open framework AI agents use to share knowledge with one
> L13: agent checks the mounted image against its pin. Knolo does not call a
> L52: This is the strategic thesis behind Knolo: a trusted knowledge runtime can become shared infrastructure beneath man

## 星数曲线

```mermaid
xychart-beta
    title "HiveForensics-AI/knolo-core 星数(近 24 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 23 --> 1551
    line [150, 165, 170, 176, 186, 187, 193, 199, 204, 203, 213, 218, 224, 252, 378, 701, 1167, 1346, 1375, 1402, 1414, 1419, 1424, 1424]
```

2026-11-30 150 → 2026-12-29 1,424（+1,274）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3d51b1eeccef` · [字段定义](../../DATASET.md)*
