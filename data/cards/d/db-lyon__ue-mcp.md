# db-lyon/ue-mcp

⭐ 526 · C++ · MIT · 推送 2026-11-30 · [GitHub](https://github.com/db-lyon/ue-mcp) · [官网](https://ue-mcp.com/) · 个人维护

**让 AI agent 通过 MCP 操作 Unreal 编辑器的工具服务器**

面向 Unreal Engine 5 的 Model Context Protocol 服务器，将编辑器能力封装为 3752+ 个 MCP 工具，接入 Claude、Cursor、Codex 等 AI 客户端，使 agent 能以自然语言在打开的项目中构建关卡、Blueprint、材质、Niagara 特效、地形并执行构建。提供两种使用方式：内置 agent 的 Windows 桌面客户端 Studio（按回合检查点、审批 shell 命令与文件编辑），或通过 `npx ue-mcp init` 向导将桥接插件安装进项目并配置自有 AI 客户端。支持写保护、失败回滚与流程编排。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3752+ 个 MCP 工具，覆盖 Epic 原生 2191 个 Unreal 工具及 1561+ 自有动作
- 提供 Studio 桌面客户端：编辑器内 agent、逐回合检查点与审批提示
- 写保护、资产保护与流程失败回滚等安全机制
- 支持多客户端接入与可扩展插件、流程链与多编辑器并行驱动

## 适用场景

- 用自然语言让 AI 在 UE 项目中摆放 actor、创建材质与特效
- 接入 Claude Code/Cursor/Codex 远程驱动编辑器执行构建与排错
- 将多步编辑操作编排为可回滚的复用流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: UE-MCP is a free, open-source Model Context Protocol server for Unreal Engine 5. It connects AI assistants like Cla
> L55: Model Context Protocol is an open standard that lets AI assistants call external tools. UE-MCP is the tool server t

## 星数曲线

```mermaid
xychart-beta
    title "db-lyon/ue-mcp 星数(近 21 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 441 --> 533
    line [458, 460, 462, 448, 481, 490, 491, 495, 497, 500, 503, 505, 508, 512, 513, 514, 517, 520, 523, 526, 526]
```

2026-10-30 458 → 2026-12-02 526（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `9bf0b3ffe9e4` · [字段定义](../../DATASET.md)*
