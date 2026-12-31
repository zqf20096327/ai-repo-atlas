# MurilloY/Neuroplex

⭐ 9 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/MurilloY/Neuroplex) · [官网](https://neuroplex.dev) · 个人维护

**把代码库变成知识图谱并经 MCP 提供给 AI 编码助手查询的工具**

Neuroplex 将任意代码库解析为独立的知识图谱仓库（brain repo），并用 tree-sitter 在本地解析文件、模块、符号、导入、调用、HTTP 路由与 MCP 工具；前端 HTTP 调用可跨仓库链接到后端路由。通过 MCP server 向 AI 编码助手提供 ask/overview/impact/flow 等 10 个工具；AI 可为图写入摘要与领域概念，代码变更后 update 刷新并标记过时知识。构建图谱不需 LLM token，AI 增强为可选步骤。需 Node.js 20+，全部本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- tree-sitter 本地解析代码为知识图谱，构建阶段无 LLM token 消耗
- 经 MCP server 提供 ask/overview/impact/flow 等 10 个查询工具
- 跨仓库链接前端 HTTP 调用与后端路由（支持 7 种语言的框架）
- 团队共享 brain：HTTP 服务加 token，支持 Docker 与 auto-sync

## 适用场景

- 快速了解陌生代码库的结构与模块关系
- 改动前让 AI 分析影响范围（哪些函数依赖此项）
- 跨前后端仓库追踪一个功能的完整调用链路
- 团队成员的 AI 助手共享同一份项目知识图谱

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L18:  Turn any codebase into a living knowledge graph and let your AI query it over MCP,
> L38: Neuroplex gives your AI a **persistent, structured memory of your project**: a separate *brain repository* that map
> L110: |**Serves it over MCP**|`ask`, `overview`, `search`, `explain`, `impact`, `path`, `neighbors`, `flow`, `source` an

## 星数曲线

```mermaid
xychart-beta
    title "MurilloY/Neuroplex 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 10
    line [3, 7, 9, 9]
```

2026-12-27 3 → 2026-12-31 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `33dc9a80772f` · [字段定义](../../DATASET.md)*
