# FalkorDB/Auryn

⭐ 477 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**给编码 agent 提供可查询的代码图数据库与 MCP 接口**

Auryn 将代码库解析为存储在 FalkorDB 中的代码图，节点包含函数、类型、表与端点及 CALLS/EXTENDS 等边；编码 agent 通过 MCP 工具遍历图并得到带文件与行号的引用。支持 17 种语言加 SQL/Oracle schema 的自动检测，增量 resync 只重解析变更文件，Python/C# 有深度语义分析。本地解析运行，图存于本机或用户自建服务器，无托管服务与遥测。需要 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 工具集：locate/related/path_between/run_cypher 等只读查询
- 17 种语言加 SQL 自动检测，跨语言追踪调用路径
- 增量 resync 只重解析变更文件及受影响代码
- 语义搜索默认开启，向量索引后台构建

## 适用场景

- 让 Claude Code 或 Cursor 等回答跨仓库、跨语言的调用链问题
- 评估改动影响面（谁调用此函数、改动波及哪些下游）
- 追踪一次请求从前端按钮到数据库表的完整路径

## 场景标签

`语义搜索` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: Auryn turns any codebase into a queryable codegraph in FalkorDB.
> L37:     A -- MCP tools --> M[Auryn]
> L81: This asks for a FalkorDB backend, **local** (bundled server, starts on demand) or **remote** (host, port, credentia

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 342 --> 489
    line [354, 385, 389, 396, 397, 400, 402, 403, 406, 445, 453, 455, 463, 468, 470, 474, 475, 477, 477]
```

2026-11-17 354 → 2026-12-16 477（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `f08b25384792` · [字段定义](../../DATASET.md)*
