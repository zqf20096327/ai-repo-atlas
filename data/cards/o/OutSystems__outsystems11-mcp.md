# OutSystems/outsystems11-mcp

⭐ 45 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/OutSystems/outsystems11-mcp) · 组织维护

**让编程 Agent 读取和演化 OutSystems 11 应用的 MCP 技能**

该仓库分发 OutSystems 11 MCP 技能，内嵌于 Service Studio（11.55.91+）的本地 MCP 服务器使外部编程 Agent 可通过 OutSystems Model API 读取应用模型（读取能力 GA）并写入模型（写入 Beta，改动经 Service Studio 的 Compare-and-Merge 审查窗口）。技能以 SKILL.md 与 AGENTS.md 格式分发，安装脚本仅面向 Claude Code，其余 Agent 需按指南手动复制文件。所有数据在本地环境运行，支持本地与气隙部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 MCP 服务器内嵌于 Service Studio，无需单独构建或激活
- 读取能力 GA（数据模型、界面、动作、查询等工具），写入能力 Beta（omlMerge/omlPublish 等工具）
- 所有模型改动默认经 Service Studio 交互式 Compare-and-Merge 审查
- 以 SKILL.md/AGENTS.md 跨工具标准分发，MCP 合同号机制处理版本兼容

## 适用场景

- 让 Claude Code 解读在 Service Studio 中打开的模块结构与依赖
- 为既有 OutSystems 应用生成入门文档与流程说明
- 通过 Model API 写入新增实体、界面和动作并经审查窗口确认

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: OutSystems 11 is the stable, trusted foundation your core operations run on. The OutSystems 11 MCP lets you moderniz
> L51: This repo distributes the OutSystems 11 MCP skill — it teaches your agent how to read and evolve the OutSystems 11 
> L20: |**Tool**|A local MCP server, embedded in Service Studio (11.55.91 and later) — the entry point for your agent.|

## 星数曲线

```mermaid
xychart-beta
    title "OutSystems/outsystems11-mcp 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 35 --> 46
    line [36, 37, 38, 40, 42, 44, 45, 45]
```

2026-11-23 36 → 2026-12-22 45（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `450d0c25fed6` · [字段定义](../../DATASET.md)*
