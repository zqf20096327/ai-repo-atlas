# ISON-format/isongraph

⭐ 19 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ISON-format/isongraph) · [官网](https://graph.ison.dev) · 组织维护

**面向 LLM 应用的多语言属图库，用 ISON 格式节省上下文 token**

ISONGraph 提供 Python、TypeScript、Rust、C++、C# 五种语言的属性图库，将图数据序列化为紧凑表格式以减少 LLM 上下文 token 占用；功能包括节点/边 CRUD、多跳遍历、路径查找、连通性与环检测、链式 Fluent API、类 Cypher 模式查询、SQL 式 ISONQL 查询语言、模式校验及跨语言几何一致的 SVG 可视化。README 给出两套基准（10 格式 100 题、5 格式 50 题）的 token 用量与准确率数据。限制：简单图不支持平行边；语义搜索为规划中未发布包；缓存前缀场景下列式布局会使更多缓存失效。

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

- 多语言实现（Python/TypeScript/Rust/C++/C#）包已发布于 PyPI/npm/crates.io
- ISONQL 声明式图查询语言，支持比较、IN、CONTAINS、MATCHES 等操作符
- 模式校验（类型、约束、边与图级约束）与规范化序列化
- 附基准测试套件：10 格式 100 题与图遍历 5 格式 50 题

## 适用场景

- 把知识图谱序列化后放进 LLM 上下文窗口
- 在 Python/TS/Rust/C#/C++ 项目中做图遍历与多跳查询
- 对图数据结构做类型与约束校验

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L12: ISONGraph is a **multi-language property graph library** designed specifically for LLM and AI applications. It is t
> L18: When working with LLMs, every token counts. Traditional graph formats like JSON, GraphML, or RDF are verbose and wa
> L120: pip install ison-graph   # includes ISONQL and schema validation (ison_graph.schema)

## 星数曲线

```mermaid
xychart-beta
    title "ISON-format/isongraph 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-25 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b8575bf63a42` · [字段定义](../../DATASET.md)*
