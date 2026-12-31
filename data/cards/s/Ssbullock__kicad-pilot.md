# Ssbullock/kicad-pilot

⭐ 93 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Ssbullock/kicad-pilot) · 个人维护

**KiCad 9/10 的 55 工具 MCP 服务器与内置 AI 聊天插件，辅助 PCB/原理图编辑**

面向 KiCad 9/10 的硬件工程工具集：一是 55 个 MCP 工具（布局、布线、通道复制、阻抗分析、检查点回滚、原理图同步、JLCPCB 导出等），纯走 KiCad IPC API，默认无 pcbnew/SWIG 依赖；二是停靠在 PCB 与原理图编辑器内的原生 AI Chat 面板，带逐项 Accept/Reject 的变更评审与暂存 diff。改动在 KiCad 内存中非破坏进行，可撤销。可接入 Claude Code、Cursor、OpenAI Codex、Antigravity 或直连 API（BYOK）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 个合并的 MCP 工具，纯 KiCad IPC API 运行（--mcp-only 零 SWIG）
- 停靠 AI Chat 面板与 Cursor 风格 Tab Assist / Cmd+K 内联编辑，逐项 Accept/Reject diff
- Rust A* 与 Dubins 差分对自动布线（预编译 wheel，无需 Rust 工具链）
- 数据手册优先的 MCU 引脚交换与约束提取

## 适用场景

- 在 KiCad 中通过对话移动/复制/布线元件并逐项评审改动
- 接入 Claude Code 或 Cursor 等 MCP 客户端驱动 PCB 编辑流程
- 整板 floorplan 规划与信号完整性审计
- 导出 JLCPCB 制造文件

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L3: **Cursor-style Tab Autocomplete, `Cmd+K` Inline Edits, Stamp-and-Chain Channel Replication, and a 55-Tool KiCad 9/10
> L77: - **KiCad 9.0 or 10.0** with IPC API enabled (`Preferences -> Plugins -> [x] Enable KiCad API`)
> L117: You can use the 55-tool MCP server directly inside any MCP client — with or without the docked KiCad plugin.

## 星数曲线

```mermaid
xychart-beta
    title "Ssbullock/kicad-pilot 星数(近 12 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 52 --> 96
    line [55, 57, 66, 70, 73, 80, 81, 84, 87, 88, 90, 93]
```

2026-12-13 55 → 2026-12-31 93（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1cdb2233fa85` · [字段定义](../../DATASET.md)*
