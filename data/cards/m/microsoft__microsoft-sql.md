# microsoft/microsoft-sql

⭐ 83 · PowerShell · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/microsoft/microsoft-sql) · 组织维护

**微软 SQL 团队发布的可安装 agent 技能插件市场**

由 Microsoft SQL 产品团队维护的可安装 Agent Plugins 市场，发布 Agent Plugins 1.0 格式包，宿主包括 GitHub Copilot、Claude Code、Codex、Cursor 与 Grok Build。提供 6 个插件：Azure SQL 开发与运维总包、本地容器开发、VS Code/MSSQL 扩展专用版、数据库管理与诊断、SQL Server 到 Azure 迁移评估、Fabric Database Hub 只读资产分析。各插件以指令与参考资料的技能文件夹形式被 agent 按任务加载，无特殊提示语法。部分插件间存在能力重叠，README 给出组合安装的取舍说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个可安装插件覆盖开发、运维、管理、迁移与 Fabric 盘点
- 支持 5 种 agent 宿主的插件市场安装方式
- 技能按任务由 agent 自动发现与加载，无需特殊提示语法
- 管理与迁移插件配合 SQL Tools MCP server（dnx 运行 NuGet 包）

## 适用场景

- 在编码 agent 中进行 Azure SQL 应用开发与数据库生命周期管理
- 对 SQL Server 做 SQL Server 到 Azure 的迁移评估与执行
- 本地用容器跑 Azure SQL Database 做开发与 CI
- 通过 Fabric Database Hub 只读盘点数据库资产与健康状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Installable agent plugins from the Microsoft SQL product team for developing applications,
> L13: Agent skills are folders of instructions and references that an agent discovers and loads when
> L17: This repository is the installable `microsoft-sql` marketplace. It publishes portable

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/microsoft-sql 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 34 --> 87
    line [38, 40, 41, 51, 60, 65, 69, 71, 74, 75, 77, 78, 79, 80, 81, 82, 83, 83]
```

2026-11-18 38 → 2026-12-17 83（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bcac589a5f43` · [字段定义](../../DATASET.md)*
