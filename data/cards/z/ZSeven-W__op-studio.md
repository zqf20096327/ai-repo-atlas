# ZSeven-W/op-studio

⭐ 8,194 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ZSeven-W/op-studio) · [官网](https://op.zseven.tech) · 个人维护 · 中文 README

**AI 原生矢量设计/原型/可编辑 3D 编辑器，内置 MCP server**

开源设计编辑器（前身为 OpenPencil），在同一画布中承载界面布局、屏幕流转、幻灯片与可逐部件编辑的 3D 场景，文档保存为 .op 源文件并可按用途选择导出（GLB、PDF、DXF、HTML、PowerPoint、前端代码等）。AI 部分通过 Agent Settings 选择 provider，桌面端可连接 Claude Code、Codex、OpenCode 等本地客户端；内置 HTTP/stdio MCP server 与 op CLI，提供 image-to-3d 技能与 agent teams 分工能力。支持 Figma/HTML 导入。桌面端经 Homebrew/Scoop/GitHub Releases 安装，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP server 与 op CLI，通过工具目录驱动建模与导出
- image-to-3d 技能：从参考图生成可按部件编辑的几何体
- 一个 .op 文件同时容纳 UI、原型、幻灯片与可编辑 3D 部件
- 支持 GLB 导出，每个可见部件保留命名 mesh 节点与材质

## 适用场景

- 从草图或截图生成界面并继续编辑图层与组件
- 为游戏或 Web 场景制作可逐部件调整的 3D 模型并导出 GLB
- 通过 MCP 客户端自动化批量设计与代码导出
- 在产品中嵌入 .op 查看器或可编辑工作区

## 场景标签

 · 领域:设计/创意工具

## 证据(README 行号)

> L153: ## AI-Native Design
> L155: Choose a provider in **Agent Settings**. The desktop app can also connect to local clients such as Claude Code, Co
> L163: The CLI drives OP Studio through HTTP MCP. Use `op start` to control the desktop canvas, `op start --web` for the 

## 星数曲线

```mermaid
xychart-beta
    title "ZSeven-W/op-studio 星数(近 12 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7650 --> 8229
    line [7698, 7815, 7861, 7913, 7999, 8052, 8078, 8107, 8150, 8165, 8181, 8181]
```

2026-12-21 7,698 → 2027-01-02 8,181（+483）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `11e8ac46dbcc` · [字段定义](../../DATASET.md)*
