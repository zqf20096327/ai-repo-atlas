# microsoft/skills-for-fabric

⭐ 1,416 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/microsoft/skills-for-fabric) · 组织维护

**为 GitHub Copilot CLI 等工具提供操作 Microsoft Fabric 的 AI 技能集**

微软官方发布的可复用 AI 助手指令与 MCP 系统集合，覆盖 SQL 数据仓库、Spark/Lakehouse、Power BI 语义模型、Eventhouse/KQL、Eventstreams、Dataflows Gen2、迁移与 medallion 架构等工作负载。通过 Copilot CLI 的 plugin marketplace 以 bundle 方式安装，或经 APM（Agent Package Manager）按单个技能安装到 copilot/claude/cursor/codex 等目标工具。部分 bundle 附带 MCP 服务器注册以获得实时数据访问，多数 Fabric 操作需 Azure 认证。三个旧 persona bundle 已退役为 fabric-skills 的弃用别名。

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

- 通过 Copilot CLI marketplace 或 APM 两种途径安装，支持按技能粒度部署
- 覆盖 SQL DW、Spark/Lakehouse、Power BI、KQL、Eventstreams 等多种 Fabric 工作负载
- 附带 MCP 服务器注册，提供对数据源与 API 的实时工具访问
- 根级 CLAUDE.md/AGENTS.md/GEMINI.md 供 Claude Code、Cursor、Windsurf、Codex 等工具克隆后自动识别

## 适用场景

- 在 Copilot CLI 中让 AI 助手为纽约出租车数据设计 medallion 架构
- 让 AI 助手整理并记录我的 Fabric 工作区
- 为 Power BI 报告与语义模型创作获取操作指引
- 以单个技能粒度将 Fabric 操作知识部署到多个 AI 编码工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Microsoft Fabric Skills are reusable AI assistant instructions for working with Microsoft Fabric. They help GitHub C
> L143: ## What is included

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/skills-for-fabric 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1268 --> 1428
    line [1281, 1325, 1339, 1347, 1352, 1353, 1356, 1358, 1360, 1364, 1368, 1371, 1377, 1379, 1384, 1389, 1395, 1398, 1401, 1402, 1406, 1410, 1412, 1413, 1415, 1415]
```

2026-11-07 1,281 → 2026-12-08 1,415（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1757d664bb39` · [字段定义](../../DATASET.md)*
