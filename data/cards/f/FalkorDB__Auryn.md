# FalkorDB/Auryn

⭐ 483 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**把代码库建成 FalkorDB 代码图，供编码代理经 MCP 查询**

Auryn 将代码库解析为存于 FalkorDB 的代码图（函数、类型、表、端点及 CALLS/EXTENDS/DEPENDS_ON 等边），编码代理通过 MCP 工具遍历图回答结构性问题，每个结论附文件与行号引用。支持 18 种语言加 SQL/Oracle 活库，自动检测与增量重同步；提供本地内嵌数据库的 quickstart、viewer 可视化、测试影响分析（coverage collect / tests-for）与跨仓库引用链接。数据与解析均在本地运行，无托管服务与遥测。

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

- 经 MCP 提供 locate/related/path_between 等图查询工具，答案带文件行号引用
- 18 种语言加 SQL 自动检测，单遍 ingest，提交时增量重同步
- 本地内嵌 FalkorDB，两条命令即可启动；读工具仅发只读 Cypher
- auryn tests-for 按代码变更输出所需测试集，配套 GitHub Action

## 适用场景

- 让编码代理准确回答谁调用某函数、改动波及哪些代码
- 跨语言追踪一次请求从 UI 到数据库的完整路径
- 在 pull request 上只运行受变更影响的测试

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: Auryn turns any codebase into a queryable codegraph in FalkorDB.
> L37:     A -- MCP tools --> M[Auryn]
> L43: 2. **Store.** The codegraph lives in FalkorDB, on your machine or a server you run.

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 20 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 388 --> 491
    line [396, 397, 400, 402, 403, 406, 445, 453, 455, 463, 468, 470, 474, 475, 477, 478, 480, 482, 483, 483]
```

2026-11-22 396 → 2026-12-21 483（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `367a344c7da8` · [字段定义](../../DATASET.md)*
