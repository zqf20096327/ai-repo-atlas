# microsoft/skills-for-fabric

⭐ 1,428 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/microsoft/skills-for-fabric) · 组织维护

**为 AI 编码工具提供操作 Microsoft Fabric 的技能与 MCP 集合**

微软官方维护的可复用 AI 助手指令集：让 GitHub Copilot CLI、Claude Code、Cursor 等兼容 AI 编码工具理解 Fabric 工作负载、API、查询模式与运维实践。以 Copilot CLI 插件市场分发 fabric-skills、powerbi-authoring、fabric-iq 三个 bundle，覆盖 SQL 数据仓库、Spark/Lakehouse、Power BI 语义模型、Eventhouse/KQL、Eventstreams、Dataflows Gen2、迁移与 medallion 架构等场景；通过 APM 可单技能安装；技能提供指引，MCP 服务器提供对数据源与 API 的实时工具访问。多数操作需 Azure 认证（az login），缺失前置 CLI 会阻塞对应工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个插件 bundle：fabric-skills（完整集）、powerbi-authoring、fabric-iq（聚焦包）
- APM（Agent Package Manager）支持按单技能安装并注册 MCP 服务器
- 包含 CLAUDE.md/AGENTS.md/GEMINI.md，克隆后可被多种 AI 编码工具自动读取
- skills 提供指引模式，MCP 服务器提供实时数据源/API 工具访问

## 适用场景

- 让 Copilot CLI 按 Fabric 最佳实践设计 medallion 架构或编写查询
- 在 VS Code/Claude Code 中管理 Power BI 语义模型与 PBIP 工作流
- 为团队分发统一的 Fabric 操作指引与 MCP 配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Microsoft Fabric Skills are reusable AI assistant instructions for working with Microsoft Fabric. They help GitHub C

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/skills-for-fabric 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1345 --> 1435
    line [1352, 1353, 1356, 1358, 1360, 1364, 1368, 1371, 1377, 1379, 1384, 1389, 1395, 1398, 1401, 1402, 1406, 1410, 1412, 1413, 1415, 1416, 1423, 1428]
```

2026-11-13 1,352 → 2026-12-12 1,428（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ceb950270c7b` · [字段定义](../../DATASET.md)*
