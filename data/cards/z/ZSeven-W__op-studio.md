# ZSeven-W/op-studio

⭐ 7,698 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ZSeven-W/op-studio) · [官网](https://op.zseven.tech) · 个人维护 · 中文 README

**面向设计师与开发者的 AI 原生矢量/原型/3D 设计编辑器**

用 Rust 与自研 Jian 渲染框架构建的开源设计编辑器（前身为 OpenPencil），支持矢量设计、原型与可编辑 3D 场景（GLB 导出）。AI 机制：自然语言生成画布 UI、编排器将页面拆解为空间子任务由多个 agent 并行生成、按模型能力分层适配提示词、内置 MCP server 供 Claude Code/Codex 等外部 agent 读写 .op 文件。.op 文件为 JSON 格式，支持 Git diff，可导出 React/Vue/Flutter/SwiftUI 等多平台代码。提供 Web 与 macOS/Windows/Linux 桌面版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Prompt→Canvas：自然语言实时生成 UI，支持 agent 团队并行分工
- 内置 MCP server（op-mcp），可接入 Claude Code/Codex/OpenCode/Kiro/Copilot CLI
- .op 文件为 JSON 的 Design-as-Code，支持 Git diff 与多平台代码导出
- 3D Stage 支持编辑 3D 场景并导出 GLB

## 适用场景

- 用自然语言生成并迭代修改 UI 设计稿
- 在终端通过 MCP agent 自动化读取与修改 .op 设计文件
- 将设计导出为 React/Flutter/SwiftUI 等前端代码
- 在浏览器或 3D 工具中复用导出的 GLB 模型

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  AI-native design for vectors, prototypes and editable 3D scenes.
> L49: One-click install into Claude Code, Codex, OpenCode, Kiro, or Copilot CLIs. Design from your terminal — read, creat
> L242: - **Text-to-design** — describe a page, get it generated on canvas in real-time with SSE streaming animation


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f40374c10c5a` · [字段定义](../../DATASET.md)*
