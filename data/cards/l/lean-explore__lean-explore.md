# lean-explore/lean-explore

⭐ 88 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/lean-explore/lean-explore) · [官网](https://www.leanexplore.com/) · 个人维护

**Lean 4 声明的语义搜索引擎：供 agent 与研究者检索定理库**

面向 Lean 4 生态的声明搜索引擎，已索引 Mathlib、Batteries、FLT 等项目。提供两种使用方式：基础包通过远程 API 检索，无需重量级 ML 依赖；或安装本地后端，使用设备端嵌入与重排模型（混合 BM25 + FAISS + 重排）。以 pip 包发布，附带 CLI、Python API 客户端，以及面向 Claude Code、Codex、Gemini CLI 的 MCP 插件/扩展，全部工具为只读。托管端点对每客户端 IP 限速 60 秒 30 次 POST。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 远程 API 与本地后端（BM25 + FAISS + 重排）两种检索路径
- 提供 MCP server 与 Claude Code / Codex / Gemini CLI 插件
- 多种排序风格：fusion、reranker、tree、tree+jev
- 含从 Lean 源码重建数据集的抽取管线

## 适用场景

- 在 Mathlib 等库中搜索相关定理与定义
- 让 Claude Code / Codex 等 agent 通过 MCP 工具检索 Lean 声明
- 本地部署带嵌入与重排模型的离线检索后端

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L18: A search engine for Lean 4 declarations. This project provides tools and resources for exploring the Lean 4 ecosyst
> L55: The repository includes a plugin for both Claude Code and Codex. It connects to
> L101: |Local Search Backend|How hybrid BM25 + FAISS + reranking works.|

## 星数曲线

```mermaid
xychart-beta
    title "lean-explore/lean-explore 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 82 --> 89
    line [83, 84, 85, 86, 87, 88, 88]
```

2026-11-27 83 → 2026-12-26 88（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `906d527013f1` · [字段定义](../../DATASET.md)*
