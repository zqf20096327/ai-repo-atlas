# Open-Source-Legal/OpenContracts

⭐ 1,588 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Open-Source-Legal/OpenContracts) · [官网](https://open-source-legal.github.io/OpenContracts/) · 组织维护

**法律文档开源后端：摄入、标注、引用图谱与 Agent 接入**

自托管的法律 AI 文档后端：将合同、SEC 文件、法规等文档摄入后构建可编程引用图谱，提供解析、权限、人工标注、结构化抽取、文档/语料级 AI Agent 与内置 MCP 服务器，全部通过 GraphQL、REST、MCP 与 React UI 四个界面访问。抽取任务经 Celery worker 分布执行，解析/嵌入/缩略图组件可插拔替换。MIT 许可，自 2019 年起迭代，属 Open Source Legal 技术栈的一部分。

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

- 一键安装 collection intelligence：Agent 描述/摘要每份文档并自动构建引用边
- 内置 MCP 服务器（/mcp/ 端点、llms.txt 与 mcp.json 发现面）供 Claude、Cursor 等客户端访问语料
- fieldset 结构化抽取经 Celery 分布执行，每单元格支持人工 approve/reject
- 解析、嵌入、缩略图组件可插拔替换，下游功能不变

## 适用场景

- 把合同/SEC 文件库变成可导航的引用图谱
- 通过 fieldset 对数百份文档批量做结构化条款抽取
- 让团队 Agent 基于人工标注语料给出有出处的回答
- 用 MCP 把文档语料接入 Claude、Cursor 等工具

## 场景标签

`知识图谱` `RAG` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: Point OpenContracts at a repository of contracts, filings or statutes and get a programmable citation graph — parsin
> L37: agent whose answers come back grounded and cited.
> L56: Spin up a document- or corpus-scoped agent in a couple of lines. Stream a chat response, or get a typed object back

## 星数曲线

```mermaid
xychart-beta
    title "Open-Source-Legal/OpenContracts 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 1548 --> 1591
    line [1551, 1553, 1555, 1557, 1559, 1561, 1563, 1566, 1569, 1573, 1574, 1578, 1581, 1582, 1586, 1585, 1586, 1587, 1588, 1588]
```

2026-11-24 1,551 → 2026-12-23 1,588（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b8ee8be8293b` · [字段定义](../../DATASET.md)*
