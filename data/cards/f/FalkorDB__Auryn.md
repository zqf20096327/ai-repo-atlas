# FalkorDB/Auryn

⭐ 485 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**把代码库变成 FalkorDB 代码图谱，供编码 agent 经 MCP 查询**

Auryn 将代码库解析为存储在 FalkorDB 中的代码图谱，节点为函数、类型、表和端点，边为 CALLS、EXTENDS、READS/WRITES、DEPENDS_ON 等关系。编码 agent 通过 MCP 工具（locate、related、path_between、run_cypher 等）遍历图谱，获得带文件与行号引用的结构性答案。支持 18 种语言加 SQL/Oracle schema 的自动检测解析，Python/C#/Rust 等 7 类语言有深度语义分析。提供增量重同步、本地语义搜索、测试影响选择（coverage/tests-for）等机制。以 pip 包和 Claude Code/Antigravity 插件分发，解析与嵌入默认在本地运行。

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

- 代码图谱存于 FalkorDB，agent 经 MCP 以只读 Cypher 查询并引用 file:line
- 18 种语言 + SQL/Oracle schema 自动检测，跨语言路径追踪（如 TS→C#→PL/SQL）
- 增量重同步：仅重解析变更文件及其影响代码
- auryn tests-for 按 COVERS 边输出 diff 所需测试

## 适用场景

- 回答"谁调用这个函数""改这个签名会影响什么"类结构问题
- 跨仓库、跨语言追踪一次请求的完整调用路径
- 评估一次改动的影响面（blast radius）与传递闭包
- 在 PR 上只运行改动所需的测试

## 场景标签

`知识图谱` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Auryn turns any codebase into a queryable codegraph in FalkorDB.
> L6: Your agent traverses it over MCP and answers from real structure, with file and line citations, instead of grepping 
> L45: 3. **Query.** Your agent traverses it through MCP and cites file and line for every claim.

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26"]
    y-axis "stars" 392 --> 493
    line [400, 402, 403, 406, 445, 453, 455, 463, 468, 470, 474, 475, 477, 478, 480, 482, 483, 484, 485]
```

2026-11-27 400 → 2026-12-26 485（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `14525ff277e0` · [字段定义](../../DATASET.md)*
