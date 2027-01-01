# schemacrawler/SchemaCrawler-AI

⭐ 16 · Java · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/schemacrawler/SchemaCrawler-AI) · 个人维护

**为 AI agent 提供 MCP 服务器以查询数据库 schema 元数据**

SchemaCrawler AI 提供一个 MCP Server，让 AI agent 以交互方式查询数据库的 schema 元数据；基于 SchemaCrawler（数据库 schema 发现与理解工具）构建，主题标签覆盖元数据抽取与逆向工程。采用 MCP Server 形式交付，供 agent 接入使用。许可为 Business Source License 1.1：源码可读取、修改与再分发，但生产与商业使用受限，需另行商业协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 MCP Server，供 AI agent 交互式查询数据库 schema 元数据
- 基于 SchemaCrawler 数据库 schema 发现与理解工具构建
- 源码可读取、修改、再分发（BUSL-1.1）

## 适用场景

- 让 AI agent 通过 MCP 查询和理解数据库表结构与元数据
- 为数据库文档生成或逆向工程提供元数据来源

## 场景标签

 · 领域:数据库工具/AI 工具集成

## 证据(README 行号)

> L15: **SchemaCrawler AI** provides an MCP Server to allow AI agents to have an interactive way to interrogate your datab
> L19: **SchemaCrawler AI** is licensed under the Business Source License 1.1 (BUSL-1.1) license.

## 星数曲线

```mermaid
xychart-beta
    title "schemacrawler/SchemaCrawler-AI 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-03 14 → 2027-01-01 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8a4a1e312fe7` · [字段定义](../../DATASET.md)*
