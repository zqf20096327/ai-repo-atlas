# spiceai/spiceai

⭐ 3,142 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/spiceai/spiceai) · [官网](https://docs.spiceai.org) · 组织维护

**为数据与 AI 应用提供加速 SQL 查询、搜索与 LLM 推理的运行时引擎**

Rust 编写的单二进制数据与 AI 引擎：通过 spicepod.yaml 声明 30+ 数据源连接，可对数据集做内存/磁盘加速与 CDC 实时刷新；提供 SQL 查询（HTTP/Arrow Flight/JDBC/ODBC）、向量与全文混合搜索，以及 OpenAI 兼容的 LLM 推理接口与 MCP server/gateway。面向构建数据驱动 AI 应用与 agent 的开发者，可作 sidecar、独立服务或分布式集群运行。本仓库包含 Apache-2.0 运行时 spiced 与 CLI；Spice.ai Cloud 与 Enterprise 为其上的可选托管/企业发行版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 数据连接器，支持本地加速与 PostgreSQL/MySQL/MongoDB 原生 CDC 复制
- 同一引擎提供 SQL 查询、向量/全文/混合搜索与 LLM 推理
- OpenAI 兼容 API、MCP server + gateway、NSQL 文本到 SQL
- 支持 sidecar、独立服务与 Apache Ballista 分布式集群部署

## 适用场景

- 为运营数据库添加实时分析副本而不增加生产负载
- 为 AI 应用和 agent 提供统一的数据查询与推理接口
- 对数据湖、数仓做联邦查询与本地加速

## 场景标签

`数据分析` `语义搜索` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L16: **Spice** (Spice.ai Open Source) is a data and AI engine that brings your data to your application. Connect it to t
> L40: - 🤖 **AI-native runtime** — OpenAI-compatible APIs, MCP server + gateway, LLM memory, NSQL text-to-SQL, multi-vecto
> L55: 3. **OpenAI-Compatible APIs**: Hosted LLM gateway (OpenAI, Anthropic, xAI, Bedrock, Google Vertex AI, Databricks) a

## 星数曲线

```mermaid
xychart-beta
    title "spiceai/spiceai 星数(近 22 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3100 --> 3166
    line [3120, 3122, 3105, 3130, 3143, 3148, 3149, 3150, 3151, 3153, 3155, 3156, 3160, 3161, 3150, 3132, 3130, 3133, 3135, 3138, 3140, 3142]
```

2026-11-01 3,120 → 2026-12-04 3,142（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5a4c2e04d9cd` · [字段定义](../../DATASET.md)*
