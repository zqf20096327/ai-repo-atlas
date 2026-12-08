# db-lyon/ue-mcp

⭐ 537 · C++ · MIT · 推送 2026-12-05 · [GitHub](https://github.com/db-lyon/ue-mcp) · [官网](https://ue-mcp.com/) · 个人维护

**通过 MCP 让 AI 助手操作 Unreal 编辑器的工具服务器**

面向 Unreal Engine 5 的开源 MCP 服务器：将编辑器的 3772+ 项操作（含 Epic 全部 2191 个原生工具）暴露为 AI 可调用的工具，连接 Claude、Cursor、Codex 等客户端。提供两种使用方式：内置 agent 的 Studio 桌面客户端（Windows，带每回合检查点、审批提示与回滚），或用 npx init 向导接入已有 AI 客户端。支持流程编排与失败回滚、写操作防护、多编辑器并行驱动及插件扩展；需 Node.js 20+，编辑器需处于运行状态才能执行改动类操作。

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

- 暴露 3772+ 编辑器操作，覆盖 Blueprint、材质、Niagara、地形、构建等
- 两种接入方式：Studio 桌面 agent 或接入 Claude Code/Cursor/Codex 等自有客户端
- 写操作防护、源控资产保护、流程失败回滚与每回合检查点
- 无 C++ 工具链时 init 可安装预编译 bridge 二进制

## 适用场景

- 用自然语言在打开的 UE 项目中搭场景、建 Blueprint 和材质
- 让 AI 执行构建并汇报编译错误
- 在已有 Claude Code/Cursor 工作流中接入 UE 编辑器操作

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: UE-MCP is a free, open-source Model Context Protocol server for Unreal Engine 5. It connects AI assistants like Cla
> L55: Model Context Protocol is an open standard that lets AI assistants call external tools. UE-MCP is the tool server t

## 星数曲线

```mermaid
xychart-beta
    title "db-lyon/ue-mcp 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 476 --> 542
    line [481, 490, 491, 495, 497, 500, 503, 505, 508, 512, 513, 514, 517, 520, 523, 526, 530, 533, 535, 536, 537, 537]
```

2026-11-08 481 → 2026-12-08 537（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `256df2311c96` · [字段定义](../../DATASET.md)*
