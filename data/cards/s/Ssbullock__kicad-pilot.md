# Ssbullock/kicad-pilot

⭐ 80 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Ssbullock/kicad-pilot) · 个人维护

**让 AI Agent 直接操作 KiCad 的 99 工具 MCP 服务与内置聊天面板**

面向 PCB 与原理图设计的 MCP 工具集：通过 KiCad 9/10 IPC API 提供 99 个工具，覆盖布局、布线、差分对调谐、铺铜、原理图编辑、DRC/ERC 检查与数据手册约束提取，可接入 Claude Code、Cursor、OpenAI Codex 等 MCP 客户端，也可作为 KiCad 内置停靠 AI Chat 面板使用，带逐变更 Accept/Reject 审查与快照回滚。所有编辑在 KiCad RAM 中进行，不直接覆写磁盘文件。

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

- 99 个 MCP 工具覆盖布局/布线/铺铜/原理图/审查流程
- 纯 IPC API 运行（--mcp-only 无 SWIG/pcbnew 依赖）
- 逐变更 Accept/Reject 审查与原子快照回滚
- 自动抓取组件数据手册并提取引脚约束

## 适用场景

- 在 KiCad 中用对话方式移动元件并自动重布线
- 多通道电路的铜线克隆复制
- MCU 引脚交换前按数据手册约束核对
- 整板 floorplan 规划与分阶段执行

## 场景标签

 · 领域:EDA/硬件设计工具

## 证据(README 行号)

> L3: **A 99-tool KiCad 9/10 MCP Engineering Harness + Native Docked `AI Chat` Plugin for PCB & Schematic Editors.**
> L100: You can use the 99-tool MCP server directly inside any MCP client — with or without the docked KiCad plugin.

## 星数曲线

```mermaid
xychart-beta
    title "Ssbullock/kicad-pilot 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 53 --> 82
    line [55, 57, 66, 70, 73, 80]
```

2026-12-13 55 → 2026-12-18 80（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `059500809d48` · [字段定义](../../DATASET.md)*
