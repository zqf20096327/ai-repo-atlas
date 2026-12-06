# OutSystems/outsystems11-mcp

⭐ 40 · C# · MIT · 推送 2026-12-02 · [GitHub](https://github.com/OutSystems/outsystems11-mcp) · 组织维护

**让编码代理经本地 MCP 服务器读取与演进 OutSystems 11 应用的技能包**

OutSystems 官方发行的技能仓库：通过内嵌于 Service Studio（11.55.91+）的本地 MCP 服务器，向 MCP 兼容编码代理暴露 O11 应用模型的读取与写入工具。读取能力（数据模型、界面、Server Action、查询等）已 GA，模型写入（实体/界面/操作变更及 oml 合并、发布）为 Beta，写入默认经 Service Studio 的 Compare-and-Merge 窗口人工审核。仓库提供 SKILL.md 技能、AGENTS.md 指令及各代理的 MCP 配置示例，全部本地运行，支持离线环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 服务器内嵌于 Service Studio 11.55.91 及以后版本，无需单独安装
- 读取工具（getDataModel/getScreen/runQuery 等）GA，模型写入为 Beta 并经 Compare-and-Merge 审核
- 同一技能适配 Claude Code、Copilot、Antigravity、Kiro、Codex CLI、Cursor 等多种代理
- 提供 MCP 契约号版本机制，技能可随 Service Studio 版本自动提示更新

## 适用场景

- 让 AI 代理解释模块结构、梳理依赖关系并生成文档
- 在既有 OutSystems 系统上做就地演进，不迁移不重写
- 在本地/离线环境中让编码代理访问应用模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: |**Tool**|A local MCP server, embedded in Service Studio (11.55.91 and later) — the entry point for your agent.|
> L51: This repo distributes the OutSystems 11 MCP skill — it teaches your agent how to read and evolve the OutSystems 11 
> L14: - **Open and neutral** — works with any MCP-compatible coding agent. Optimized today for Claude Code, with GitHub C

## 星数曲线

```mermaid
xychart-beta
    title "OutSystems/outsystems11-mcp 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-06"]
    y-axis "stars" 24 --> 41
    line [25, 31, 32, 33, 34, 36, 37, 38, 40, 40]
```

2026-11-06 25 → 2026-12-06 40（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c7a5ced2813b` · [字段定义](../../DATASET.md)*
