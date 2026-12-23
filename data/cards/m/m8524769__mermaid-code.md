# m8524769/mermaid-code

⭐ 22 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/m8524769/mermaid-code) · [官网](https://mermaid-code.com) · 个人维护 · 中文 README

**面向 AI 工作流的桌面 Mermaid 图表编辑器**

基于 mermaid-live-editor 的分支，以 Tauri 打包的 macOS/Windows 桌面 Mermaid 图表编辑器。在 Web 编辑器基础上增加：本地文件夹浏览与多标签编辑、文件监视自动刷新预览、内置 AI Agent 面板（可在应用内与 Claude Code、Codex、Antigravity 对话生成/修改图表）、以及让任意 MCP 客户端（如 Cursor）通过 localhost:37079 调用 list_diagrams/preview_diagram/search_icons 三个工具的内置 MCP 服务器。所有数据保留本地，安装版未经 Apple 签名需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AI Agent 面板，可在应用内调用 Claude Code/Codex/Antigravity 生成与修改 .mmd 文件
- 内置 MCP 服务器（localhost:37079），提供 list_diagrams、preview_diagram、search_icons 工具
- 本地文件管理：文件夹树浏览、SVG 缩略图网格、多标签编辑、自动保存、文件监视刷新预览
- 离线渲染内置 Iconify 图标包（SVG Logos / Font Awesome 7）

## 适用场景

- 在本地项目中让 AI Agent 直接读写并预览 Mermaid 架构图、流程图
- 以桌面应用管理本地 .mmd 文件的打开、编辑与保存
- 通过 MCP 让 Cursor 等 AI 客户端免复制粘贴地操作图表

## 场景标签

 · 领域:开发工具/图表编辑

## 证据(README 行号)

> L7: A desktop Mermaid diagram editor app built on Mermaid Live Editor, enhanced with local file management and AI agent 
> L13: Mermaid Code is designed around AI-native diagram workflows.
> L55: ### Desktop App (Tauri)

## 星数曲线

```mermaid
xychart-beta
    title "m8524769/mermaid-code 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-05", "2026-12-13", "2026-12-23"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-11-24 19 → 2026-12-23 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `46842ef2476a` · [字段定义](../../DATASET.md)*
