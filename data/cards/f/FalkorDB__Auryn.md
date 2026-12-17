# FalkorDB/Auryn

⭐ 480 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**为编码 agent 把代码库建成本地代码图谱并供 MCP 查询**

Auryn 将代码库解析为存储在 FalkorDB 中的代码图谱（函数、类型、表、端点及 CALLS/EXTENDS 等边），编码 agent 通过 MCP 工具遍历查询，回答附文件与行号引用。支持 16 种编程语言加 SQL/Oracle schema 的自动检测，提供增量重同步、语义向量搜索、跨仓库引用链接与按 diff 筛选测试。快速开始仅需 pip 安装加两条命令，数据库以进程内嵌入式方式启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代码图谱存储于 FalkorDB，agent 经 MCP 以只读 Cypher 查询并附 file:line 引用
- 提交时增量重同步，只重解析变更文件及其影响范围
- 语义搜索默认开启，嵌入在后台构建，支持本地或自配嵌入 API
- 16 种语言统一节点/边词表，单条查询可跨 TypeScript/C#/PL/SQL 追踪调用链

## 适用场景

- 让编码 agent 回答'谁调用了这个函数/改动影响面'这类结构问题
- 跨仓库、跨语言追踪一次请求从 UI 到数据库的路径
- 在 PR 上只运行 diff 所需的测试

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: Auryn turns any codebase into a queryable codegraph in FalkorDB.
> L37:     A -- MCP tools --> M[Auryn]
> L43: 2. **Store.** The codegraph lives in FalkorDB, on your machine or a server you run.

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 376 --> 487
    line [385, 389, 396, 397, 400, 402, 403, 406, 445, 453, 455, 463, 468, 470, 474, 475, 477, 478]
```

2026-11-18 385 → 2026-12-17 478（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a17f19e5599e` · [字段定义](../../DATASET.md)*
