# Ssbullock/kicad-pilot

⭐ 73 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Ssbullock/kicad-pilot) · 个人维护

**99 工具的 KiCad 9/10 MCP 服务器与内置 AI 聊天插件，服务 PCB/原理图设计**

面向 KiCad 9/10 的 MCP 工具集（99 个工具）与可停靠在 PCB/原理图编辑器内的 AI Chat 插件。通过 KiCad IPC API（kicad-python）与 kicad-cli 实现实时在 RAM 中的非破坏性编辑，覆盖布局、布线、差分对、铜皮铺铜、GND 缝合、平面规划（Plan Mode floorplanning）、数据表优先的 MCU 引脚交换与 Cursor 风格的逐条 Accept/Reject 审阅。支持接入 Claude Code、Cursor、OpenAI Codex、Antigravity 等 MCP 客户端，也可独立使用 MCP 服务器。要求 KiCad 9.0/10.0 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 99 个 MCP 工具，纯 KiCad IPC API，零 pcbnew/SWIG 依赖
- 内置可停靠 AI Chat 面板，PCB 与原理图编辑器自动停靠
- Plan Mode 整板平面规划与可行性检查
- Cursor 风格 Accept/Reject 审阅与原理图分阶段写入
- 可选 Rust A* 与 Dubins 差分对自动布线（KiCadRoutingTools，--with-router 自动安装）

## 适用场景

- 在 KiCad 中用自然语言驱动的 AI 助手完成布局布线等 PCB 编辑操作
- 通过 Plan Mode 生成整板平面规划并在执行前审阅
- 多通道电路铜皮复制与差分对等长绕线
- 引脚交换与数据表约束自动同步

## 场景标签

 · 领域:EDA/硬件设计

## 证据(README 行号)

> L3: **A 99-tool KiCad 9/10 MCP Engineering Harness + Native Docked `AI Chat` Plugin for PCB & Schematic Editors.**
> L5: Plug KiCad directly into **Claude Code**, **Cursor**, **OpenAI Codex**, **Antigravity**, or any MCP-compatible AI wo

## 星数曲线

```mermaid
xychart-beta
    title "Ssbullock/kicad-pilot 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 54 --> 74
    line [55, 57, 66, 70, 73]
```

2026-12-13 55 → 2026-12-17 73（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `75a50ec0285d` · [字段定义](../../DATASET.md)*
