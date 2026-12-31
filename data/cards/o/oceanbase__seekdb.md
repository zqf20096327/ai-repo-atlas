# oceanbase/seekdb

⭐ 3,291 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/oceanbase/seekdb) · [官网](https://seekdb.ai) · 组织维护

**面向 Agent 的 AI 原生搜索数据库，统一向量/全文/结构化检索**

OceanBase 团队开发的搜索数据库，将向量、全文、结构化与半结构化数据统一到单一 SQL 引擎中，定位为 Agent 的状态存储。关键机制包括异步索引流水线（Change Stream）与两级 HNSW 使新写入向量立即可查、内核级 Copy-on-Write 的 FORK/MERGE 沙箱支持 Agent 试验与回滚、单条 SQL 内完成混合检索。兼容 MySQL 协议，可作为嵌入式库、单机服务或分布式集群运行，提供 Python/Node.js/Go SDK 与 Docker、二进制等部署方式。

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

- 向量+全文+标量过滤在单条 SQL 中执行，无需客户端合并
- FORK DATABASE 秒级快照、MERGE 提交或 DROP 回滚的内核级 COW 沙箱
- 异步索引流水线（Change Stream）解耦写入与索引构建
- MySQL 协议兼容，提供 Python/JavaScript/Go 嵌入式 SDK

## 适用场景

- 为 Agent 提供持续写入记忆并毫秒级检索的状态存储
- 用 FORK/MERGE 沙箱让 Agent 安全探索并回滚
- 构建需要向量+全文混合检索的 RAG 知识库
- 在嵌入式或边缘设备上运行本地搜索数据库

## 场景标签

`RAG` `语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: # **Write. Search. Fork. The State Store for AI Agents.**
> L42: MySQL-compatible · Embedded or Server · Hybrid Vector + Full-text Search · COW Sandbox
> L291:  🎯 Agentic AI — Memory, Sandbox & State
> L299: - **Hybrid retrieval** — vector + full-text + relational in one SQL

## 星数曲线

```mermaid
xychart-beta
    title "oceanbase/seekdb 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 3261 --> 3293
    line [3265, 3263, 3265, 3266, 3269, 3270, 3272, 3273, 3272, 3274, 3276, 3279, 3280, 3284, 3286, 3287, 3286, 3288, 3289, 3287, 3291]
```

2026-12-01 3,265 → 2026-12-31 3,291（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9b3763f27f22` · [字段定义](../../DATASET.md)*
