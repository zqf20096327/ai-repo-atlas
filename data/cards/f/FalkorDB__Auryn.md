# FalkorDB/Auryn

⭐ 453 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**为编码代理提供代码库图谱查询与跨语言调用追踪**

Auryn 将代码库解析为存储在 FalkorDB 中的代码图谱，编码代理通过 MCP 协议查询该图谱，获取函数调用、类型继承、端点与表读写等结构信息，并附带文件与行号引用。支持 16 种语言及 SQL/Oracle 实时数据库，通过 tree-sitter、Jedi、Roslyn 等引擎解析；本地解析，不依赖托管服务，图数据存于本机或用户自运行的服务器。提供快速启动、增量同步、语义搜索与本地查看器；使用需 Python 3.12+。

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

- 将代码库构建为 FalkorDB 代码图谱，代理经 MCP 查询并获 file:line 引用
- 16 种语言加 SQL/Oracle 实时库，统一节点与边类型跨语言追踪
- 增量同步仅重解析变更文件；内置嵌入式 FalkorDB 无需守护进程即可启动
- 语义/向量搜索默认开启，写入只读查询（GRAPH.RO_QUERY）

## 适用场景

- 让编码代理回答谁调用某函数、改动影响范围等结构性问题
- 跨仓库、跨语言追踪一条请求从 UI 到数据库的路径
- 本地解析代码库并可视化调用图谱

## 场景标签

`语义搜索` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: ### The codegraph for your coding agents
> L5: Auryn turns any codebase into a queryable codegraph in FalkorDB.
> L6: Your agent traverses it over MCP and answers from real structure, with file and line citations, instead of grepping 

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 12 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 343 --> 463
    line [353, 354, 385, 389, 396, 397, 400, 402, 403, 406, 445, 453]
```

2026-11-15 353 → 2026-12-06 453（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4efa60410ebb` · [字段定义](../../DATASET.md)*
