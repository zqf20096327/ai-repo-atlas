# mimfort/rag_for_git

⭐ 21 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mimfort/rag_for_git) · 个人维护

**基于仓库级 RAG 的 AI 代码审查工具：生成有出处的 PR 行内评论**

以 MCP 服务器与 Claude Code/Codex 插件形式交付的 AI 代码审查工具。混合检索（pgvector ANN + BM25）结合 Neo4j 代码图提供整仓上下文，行内评论锚定真实变更行并要求引用实际代码，带指纹去重防止重复发布。工作流以命名技能交付：review-pr 找 bug、ask 代码问答、pr-walkthrough 阅读指南、性能与可维护性专项审查，以及任务创建/拆解（写入需确认）。依赖 Python 3.11–3.13、外部 Voyage 服务与 PostgreSQL/ParadeDB、Neo4j。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索 + 代码图的整仓上下文（base 索引 + PR overlay）
- 发布需引用真实变更代码，GitHub 建议仅在 RIGHT 侧可安全应用时输出
- 隐藏指纹幂等去重，防止重复发布同一发现
- MCP 服务器 + Claude Code/Codex 插件，reviewer install 一键接入客户端

## 适用场景

- 团队共享主机上部署统一的 PR 审查服务
- 用 ask 对不熟悉的代码库做带 path:line 出处的入门问答
- 针对性能或可维护性维度做聚焦审查

## 场景标签

`代码审查` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L5: AI-assisted pull-request reviews grounded in whole-repository context: hybrid search, a code
> L95: project, and `provider_options`, and tool results return selected code context to the AI client.
> L149: context, analyzes changed files, verifies candidate findings, and publishes only grounded results.

## 星数曲线

```mermaid
xychart-beta
    title "mimfort/rag_for_git 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-14", "2026-12-24"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-25 20 → 2026-12-24 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `2831b07fd3e5` · [字段定义](../../DATASET.md)*
