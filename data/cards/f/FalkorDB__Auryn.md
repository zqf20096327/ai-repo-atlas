# FalkorDB/Auryn

⭐ 483 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**把代码库建成图数据库，供编码 Agent 经 MCP 查询调用关系**

Auryn 将代码库解析为存于 FalkorDB 的代码图谱（函数、类型、端点及 CALLS/EXTENDS/READS 等边），编码 Agent 通过 MCP 工具（locate/related/path_between 等）遍历图谱，回答带文件与行号引用。支持 17 种语言加 SQL/Oracle 模式，跨仓库引用关联，提交时增量重同步。解析与嵌入均本地运行，读写工具仅发只读查询。需 Python ≥ 3.12；嵌入式数据库仅限 Apple-silicon macOS 与 glibc ≥ 2.34 的 Linux，其余平台需指向远程 FalkorDB。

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

- MCP 工具集：索引、定位、关联遍历、路径查询、只读 Cypher
- 17 种语言自动检测，跨语言/跨仓库调用链追踪
- 提交/保存时增量重同步，仅重解析变更文件
- 语义搜索默认开启，嵌入后台构建

## 适用场景

- 让编码 Agent 回答谁调用某函数、改动影响范围等问题
- 跨语言追踪请求从 UI 到数据库的路径
- 按 diff 筛选需要运行的测试

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L6: Your agent traverses it over MCP and answers from real structure, with file and line citations, instead of grepping 
> L37:     A -- MCP tools --> M[Auryn]
> L43: 2. **Store.** The codegraph lives in FalkorDB, on your machine or a server you run.

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 19 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 388 --> 491
    line [396, 397, 400, 402, 403, 406, 445, 453, 455, 463, 468, 470, 474, 475, 477, 478, 480, 482, 483]
```

2026-11-21 396 → 2026-12-20 483（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4e535b2ff21c` · [字段定义](../../DATASET.md)*
