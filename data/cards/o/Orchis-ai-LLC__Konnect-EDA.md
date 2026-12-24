# Orchis-ai-LLC/Konnect-EDA

⭐ 319 · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Orchis-ai-LLC/Konnect-EDA) · [官网](https://konnect-eda.orchis.ai) · 组织维护

**让 Claude/Codex 通过 MCP 直接设计 KiCad PCB 的插件**

面向 KiCad 10 的原生插件（单个 Rust 二进制），通过 MCP 协议向 Claude、Codex 等 AI 助手开放 240 个工具、21 个按需工具集，覆盖原理图绘制、PCB 布局布线、ERC/DRC 检查、JLCPCB 元件搜索、参考电路模板和制造文件导出。原理图通过直接编辑 .kicad_sch 文件实现，PCB 通过 KiCad IPC API 实时操作。闭源商业软件，beta 期免费，1.0 后个人用途免费、企业需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 240 个工具、21 个按需工具集，覆盖原理图/PCB/检查/导出全流程
- 通过 KiCad IPC API 与 kicad-cli 直接操作项目， undo/redo 感知
- 捆绑 skills 和 agents，教 AI KiCad 设计惯例
- 本地运行，不发送遥测、分析或更新检查数据

## 适用场景

- 用 Claude 对话式完成 KiCad 原理图绘制和 PCB 布局
- AI 辅助运行 ERC/DRC 检查并生成 Gerber 等制造文件
- 从 USB-C、STM32 等参考电路模板快速起步设计

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: **Your AI designs the board. KiCad stays in charge.** Konnect-EDA is a native KiCad
> L15: design schematics and PCBs through the Model Context Protocol
> L18: **240 tools across 21 on-demand toolsets.** Schematic capture, PCB layout and

## 星数曲线

```mermaid
xychart-beta
    title "Orchis-ai-LLC/Konnect-EDA 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 182 --> 329
    line [194, 206, 207, 210, 212, 218, 226, 230, 237, 245, 248, 250, 256, 264, 267, 271, 277, 282, 287, 292, 297, 302, 306, 309, 315, 317]
```

2026-11-25 194 → 2026-12-24 317（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d76bf3699cb2` · [字段定义](../../DATASET.md)*
