# lean-explore/lean-explore

⭐ 88 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/lean-explore/lean-explore) · [官网](https://www.leanexplore.com/) · 个人维护

**面向 Lean 4 开发者与 agent 的声明搜索引擎**

LeanExplore 为 Lean 4 声明提供搜索服务，已索引 Mathlib、Batteries、FLT 等项目。提供 Python 包与 CLI，默认走远程 API（无需重型 ML 依赖）；可加装本地后端，用设备端 embedding 与 reranking 模型运行混合检索（BM25 + FAISS + reranking）。内置 MCP server 及 Claude Code/Codex 插件，工具均为只读；托管端点对每客户端 IP 有 60 秒 30 次 POST 的限流。附引用论文与文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 索引 Mathlib 等 9 个 Lean 4 项目的声明
- 本地后端采用 BM25 + FAISS + reranking 混合检索
- 提供 MCP server 与 Claude Code/Codex 插件
- 附 CLI，可获取数据文件并以本地后端启动服务

## 适用场景

- 在写 Lean 4 证明时查找相关声明
- 让 Claude Code/Cursor 等 MCP 客户端检索 Lean 声明
- 在本地运行索引数据做声明搜索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3:  A search engine for Lean 4 declarations
> L18: A search engine for Lean 4 declarations. This project provides tools and resources for exploring the Lean 4 ecosyst
> L55: The repository includes a plugin for both Claude Code and Codex. It connects to

## 星数曲线

```mermaid
xychart-beta
    title "lean-explore/lean-explore 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 82 --> 89
    line [83, 84, 85, 86, 87, 88]
```

2026-11-25 83 → 2026-12-24 88（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bbabbb400a6b` · [字段定义](../../DATASET.md)*
