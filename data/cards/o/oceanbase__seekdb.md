# oceanbase/seekdb

⭐ 3,292 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/oceanbase/seekdb) · [官网](https://seekdb.ai) · 组织维护 · 中文 README

**面向 Agent 存储的 AI 原生搜索数据库，统一向量/文本/结构化检索**

由 OceanBase 团队开发的搜索数据库，将向量、全文、结构化与半结构化数据统一到单个引擎，定位为 AI Agent 的状态存储。提供嵌入式库、单机服务器与 OceanBase 分布式集群三种运行形态，兼容 MySQL 协议。关键机制包括：异步索引管线（Change Stream）与两级 HNSW 支持流式写入后即时可查；FORK/MERGE 实现内核级 copy-on-write 沙箱供 Agent 试错与回滚；混合检索在单条 SQL 中完成。Apache 2.0 许可。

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

- 向量 + 全文 + 标量过滤在单条 SQL 中执行混合检索
- FORK DATABASE / MERGE 的内核级 COW 沙箱，秒级快照无数据拷贝
- 异步索引管线（Change Stream）+ 两级 HNSW，写入不等待索引构建
- MySQL 协议兼容，提供 Python/Node.js/Go 嵌入式 SDK

## 适用场景

- 为 Agent 存储持续写入的记忆与状态并即时检索
- 用 FORK/MERGE 沙箱让 Agent 安全试错与回滚
- 搭建 RAG 与知识库的混合检索后端
- 嵌入式或边缘设备上的本地向量/全文搜索

## 场景标签

`语义搜索` `向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: # **Write. Search. Fork. The State Store for AI Agents.**
> L42: MySQL-compatible · Embedded or Server · Hybrid Vector + Full-text Search · COW Sandbox
> L131: Built on the proven OceanBase SQL engine. Works as an embedded library,

## 星数曲线

```mermaid
xychart-beta
    title "oceanbase/seekdb 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3261 --> 3294
    line [3263, 3265, 3266, 3269, 3270, 3272, 3273, 3272, 3274, 3276, 3279, 3280, 3284, 3286, 3287, 3286, 3288, 3289, 3287, 3291, 3292, 3292]
```

2026-12-03 3,263 → 2027-01-02 3,292（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `286d58637e4b` · [字段定义](../../DATASET.md)*
