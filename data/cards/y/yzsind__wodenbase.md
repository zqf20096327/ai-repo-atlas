# yzsind/wodenbase

⭐ 632 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/yzsind/wodenbase) · 个人维护 · 中文 README

**面向 HTAP 与 AI agent 的 MySQL 兼容数据库**

以 Rust 编写的 MySQL 兼容数据库：通过 MySQL classic 协议让多数应用免改代码迁移，在同一份数据上提供事务、分析与向量/属性图检索的 HTAP 能力。面向 AI agent 场景，提供 AI_GENERATE/AI_EMBED 等 SQL 内模型调用、REST SQL API 与 MCP Server（表发现、schema 检查、SQL 执行、会话管理），支持 RAG、GraphRAG 与 agent 持久记忆。模型权重与推理在库外运行。提供各平台预编译包、Docker 镜像与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MySQL classic 协议兼容，支持 binlog 复制分阶段迁移
- 关键字、向量、图检索可合并到一条 SQL
- SQL 内模型调用：AI_GENERATE 文本生成与 AI_EMBED 嵌入
- MCP Server 与 REST SQL API 共享 HTTP 监听与账号权限

## 适用场景

- 为 agent 提供事务数据、向量与知识图谱的统一存储检索
- 现有 MySQL 应用不停机迁移并获得 HTAP 分析能力
- 通过 MCP 让 agent 发现 schema 并执行 SQL 管理会话

## 场景标签

`知识图谱` `RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L17: Built in Rust, wodenbase aims to be **the best replacement and upgrade for MySQL**.
> L27: |**Built for AI agents**|Recommend in-stock products, combine keyword, vector and graph search in one SQL query, an
> L229: property graph storage and retrieval, and SQL access to external models for

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/wodenbase 星数(近 20 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 236 --> 668
    line [272, 274, 276, 405, 421, 461, 494, 495, 497, 521, 533, 544, 553, 560, 563, 566, 579, 621, 632, 632]
```

2026-12-10 272 → 2027-01-02 632（+360）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `19eeeb00e04d` · [字段定义](../../DATASET.md)*
