# Open-Source-Legal/OpenContracts

⭐ 1,593 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Open-Source-Legal/OpenContracts) · [官网](https://open-source-legal.github.io/OpenContracts/) · 组织维护

**法律 AI 的开源文档后端：语料入库、标注、引用图谱与 Agent**

自托管的法律文档后端：将合同、SEC 文件、法规等入库为语料库，解析后构建可编程引用图谱，提供 GraphQL/REST API、内置 MCP 服务器与 React UI 三个访问面。机制包括人工标注作为图谱基准、fieldset 结构化抽取（Celery 并行、逐格人工审核）、可插拔解析/嵌入管线、向量与全文检索、版本化语料库（可 fork）。MIT 许可，桌面版支持单人本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装 intelligence bundle：Agent 摘要文档并自动构建引用边
- 内置 MCP 服务器，Claude/Cursor 等 MCP 客户端可直接检索语料并提议标注
- fieldset 结构化抽取：自然语言查询跨数百文档运行，人工逐格审批
- 语料库版本控制与 fork：分支、共享、恢复任意版本

## 适用场景

- 把合同/SEC 文件库转成可导航的引用图谱并溯源提问
- 让外部 Agent 通过 MCP 检索和标注自有语料库
- 跨数百份文档批量跑字段抽取并人工审核结果
- 团队协作标注法律文档并共享语料

## 场景标签

`知识图谱` `RAG` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: Point OpenContracts at a repository of contracts, filings or statutes and get a programmable citation graph — parsin
> L9: > Same graph, three surfaces: a **GraphQL + REST API** for your apps, a **Model Context Protocol** server for your a
> L98: |Backend|**OpenContracts** (this repository)|Document backend: ingestion, annotation, permissions, citation graph a

## 星数曲线

```mermaid
xychart-beta
    title "Open-Source-Legal/OpenContracts 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1552 --> 1596
    line [1555, 1557, 1559, 1561, 1563, 1566, 1569, 1573, 1574, 1578, 1581, 1582, 1586, 1585, 1586, 1587, 1588, 1589, 1590, 1593]
```

2026-11-27 1,555 → 2026-12-26 1,593（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `986d58958b50` · [字段定义](../../DATASET.md)*
