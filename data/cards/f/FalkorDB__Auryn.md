# FalkorDB/Auryn

⭐ 468 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**把代码库构建为可查询代码图，供编码 agent 经 MCP 引用查询**

将任意代码库解析为存入 FalkorDB 的代码图（函数、类型、表、端点及 CALLS/EXTENDS/DEPENDS_ON 等边），编码 agent 通过 MCP 工具遍历图回答结构问题，每条结论附文件与行号引用；支持 16 种语言加 SQL/Oracle schema，提交时增量重同步，语义搜索默认开启。本地运行，支持嵌入式 FalkorDB 或远程后端；C# 深度分析需 .NET SDK，否则回退 tree-sitter。提供 CLI 与图形查看器。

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

- agent 经 MCP 获得多个图查询工具（locate/related/path_between/run_cypher 等），只读查询
- 16 种语言统一节点/边模型，支持跨仓库与跨语言调用链追踪
- 增量重同步仅重解析变更文件，语义向量索引后台自动构建
- 解析在本地运行，无托管服务与遥测，读工具仅发只读查询

## 适用场景

- 让编码 agent 回答'谁调用这个函数/改签名影响什么'这类结构问题
- 追踪一个请求从 UI 组件到数据库表的全链路
- 在提交时增量更新代码图保持答案最新

## 场景标签

`语义搜索` `知识图谱` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Auryn turns any codebase into a queryable codegraph in FalkorDB.
> L37:     A -- MCP tools --> M[Auryn]
> L43: 2. **Store.** The codegraph lives in FalkorDB, on your machine or a server you run.

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 16 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 342 --> 479
    line [353, 354, 385, 389, 396, 397, 400, 402, 403, 406, 445, 453, 455, 463, 468, 468]
```

2026-11-15 353 → 2026-12-11 468（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b04c2f613487` · [字段定义](../../DATASET.md)*
