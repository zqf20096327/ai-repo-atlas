# ZSeven-W/op-studio

⭐ 8,078 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ZSeven-W/op-studio) · [官网](https://op.zseven.tech) · 个人维护 · 中文 README

**给设计师与开发者的开源 AI 编辑器：界面设计、原型与可编辑 3D**

Rust 编写、支持原生桌面与 WebAssembly 的矢量设计编辑器（前身为 OpenPencil），一个文档可同时容纳界面布局、屏幕流转、幻灯片与可编辑 3D 部件；内置 MCP 服务器（HTTP 与 stdio）、`op` CLI、Figma 导入、GLB/DXF/PDF/PPTX 等导出，以及参考图建模的 agent 技能。AI 部分通过 Agent Settings 选择 provider，或连接 Claude Code、Codex 等本地客户端；绘图、布局、原型等核心编辑功能也可独立使用。macOS 用 Homebrew，Windows 用 Scoop/安装包，Linux 提供 AppImage/deb，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 MCP 服务器与 `op` CLI，通过 HTTP MCP 驱动画布
- 文档内混合 UI、原型与可编辑 3D，GLB 导出保留命名网格节点
- 支持 Figma .fig 导入与 React/Tailwind 代码生成
- 参考图建模 skill 引导 agent 从三视图生成可编辑几何

## 适用场景

- 从草图或截图生成界面再手动调整图层与组件
- 制作可点击原型并导出 HTML/PDF/PPT
- 逐部件编辑 3D 模型并导出 GLB 供其他工具使用
- 通过 MCP 客户端或 CLI 自动化批量设计编辑

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7:  Design interfaces, prototype interactions and build 3D models you can edit part by part.
> L153: ## AI-Native Design
> L155: Choose a provider in **Agent Settings**. The desktop app can also connect to local clients such as Claude Code, Co

## 星数曲线

```mermaid
xychart-beta
    title "ZSeven-W/op-studio 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 7660 --> 8116
    line [7698, 7815, 7861, 7913, 7999, 8052, 8078]
```

2026-12-21 7,698 → 2026-12-27 8,078（+380）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `0b30d1a90a4a` · [字段定义](../../DATASET.md)*
