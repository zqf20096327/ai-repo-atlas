# Open-Source-Legal/OpenContracts

⭐ 1,588 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Open-Source-Legal/OpenContracts) · [官网](https://open-source-legal.github.io/OpenContracts/) · 组织维护

**为团队提供文档引用图谱构建与 AI 问答的开源平台**

自托管、MIT 许可的文档智能平台：读取合同、文件、法规等文档仓库，提供解析、权限、人工标注、结构化抽取、AI agent 与内置 MCP 服务器，统一封装在 GraphQL + REST API 之后。一键安装后 agent 会为每份文档生成描述与摘要，并自动检测和解析引用构建可导航的引用图谱。抽取通过 Celery worker 并行执行，人工逐格审批。解析、嵌入等组件可插拔替换。平台自 2019 年起维护。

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

- 文档与语料级 AI agent，两行 Python 即可流式调用
- 内置 MCP 服务器，Claude/Cursor 等 MCP 客户端可直接检索语料并提议标注
- fieldset 定义自然语言查询列，跨数百份文档的结构化抽取与人工审批
- 解析器、嵌入器、缩略图器均为可插拔管道组件

## 适用场景

- 把合同、SEC 文件或法规仓库变成可导航的引用图谱
- 在语料范围内向 agent 提问并获得带引用的答案
- 用 fieldset 批量抽取合同条款到表格
- 通过 MCP 把文档语料接入自己的 AI agent 工具链

## 场景标签

`文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: Point OpenContracts at a repository of contracts, filings or statutes and get a programmable citation graph — parsin
> L37: agent whose answers come back grounded and cited.

## 星数曲线

```mermaid
xychart-beta
    title "Open-Source-Legal/OpenContracts 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1548 --> 1591
    line [1551, 1553, 1555, 1557, 1559, 1561, 1563, 1566, 1569, 1573, 1574, 1578, 1581, 1582, 1586, 1585, 1586, 1587, 1588, 1588]
```

2026-11-23 1,551 → 2026-12-22 1,588（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8c3d3a7baf52` · [字段定义](../../DATASET.md)*
