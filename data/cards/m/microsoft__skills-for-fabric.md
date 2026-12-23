# microsoft/skills-for-fabric

⭐ 1,454 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/microsoft/skills-for-fabric) · 组织维护

**为 Copilot CLI/Claude 等工具提供 Microsoft Fabric 操作技能包**

微软官方发布的 AI 助手指令与 MCP 配置集合，帮助 GitHub Copilot CLI、Claude Code、Cursor 等兼容编码工具理解 Fabric 工作负载、API、查询模式与运维实践。通过 Copilot CLI 的插件市场安装 fabric-skills、powerbi-authoring、fabric-iq 等捆绑包，支持自动更新检查、APM 单技能安装（--target/--skill/--global 标志）与五个内置 agent 部署。多数操作需 Azure 认证（az login）；部分工作流依赖 eventhouse-cli 等外部 CLI，缺失时阻塞。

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

- 三个捆绑包：fabric-skills、powerbi-authoring、fabric-iq，另有 preview 插件
- APM 支持单技能安装并部署至 copilot/claude/cursor/codex 等目标工具
- 捆绑 MCP 服务器提供对 Fabric 数据源与 API 的实时工具访问
- 根目录 CLAUDE.md/AGENTS.md/GEMINI.md 克隆后自动被各工具识别

## 适用场景

- 让 Copilot CLI 帮我设计 Fabric medallion 架构或编写 KQL 查询
- 在 VSCode/Claude Code 中操作 Power BI 语义模型与 PBIP 工作流
- 通过 agent 完成 Fabric 工作区文档化与迁移任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Microsoft Fabric Skills are reusable AI assistant instructions for working with Microsoft Fabric. They help GitHub C
> L241: GitHub Copilot CLI plugin installation is the recommended path. This repository also includes root-level configura

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/skills-for-fabric 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1372 --> 1461
    line [1379, 1384, 1389, 1395, 1398, 1401, 1402, 1406, 1410, 1412, 1413, 1415, 1416, 1423, 1428, 1430, 1432, 1436, 1439, 1443, 1444, 1447, 1453, 1454]
```

2026-11-24 1,379 → 2026-12-23 1,454（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `498486325fc8` · [字段定义](../../DATASET.md)*
