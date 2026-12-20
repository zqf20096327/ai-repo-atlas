# m8524769/mermaid-code

⭐ 22 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/m8524769/mermaid-code) · [官网](https://mermaid-code.com) · 个人维护 · 中文 README

**桌面 Mermaid 图表编辑器，带本地文件管理与 AI Agent 集成**

基于 mermaid-live-editor fork 的 Tauri 桌面应用：多标签编辑 .mmd 文件、文件夹侧边栏与缩略图预览、文件变更监听自动刷新预览、可视化配置表单与离线图标包。内置 AI Agent 面板可在应用内与 Claude Code、Codex、Antigravity 对话生成/修改图表，并通过内置 MCP 服务器（端口 37079）让外部 agent 读写图表。提供 macOS/Windows 安装包与 Homebrew 安装；macOS 因未签名需手动放行。开发构建需 Node.js ≥24、pnpm、Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，提供 list_diagrams/preview_diagram/search_icons 三个工具
- AI Agent 面板支持 Claude Code/Codex/Antigravity，按文件夹保留会话历史
- 本地文件系统访问、文件监听自动刷新预览、多标签与自动保存
- 内置 Iconify 图标包离线渲染，无需 CDN

## 适用场景

- 让 AI agent 直接读写项目中的 Mermaid 图表并实时预览
- 本地管理大型 .mmd 图表文件夹（缩略图浏览、多标签编辑）
- 从代码生成架构图并保存到文档目录

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: A desktop Mermaid diagram editor app built on Mermaid Live Editor, enhanced with local file management and AI agent 
> L55: ### Desktop App (Tauri)
> L88: Mermaid Code includes a built-in MCP server that lets AI agents interact with the app directly.

## 星数曲线

```mermaid
xychart-beta
    title "m8524769/mermaid-code 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-05", "2026-12-13", "2026-12-20"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-11-21 19 → 2026-12-20 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `57c4f7224c66` · [字段定义](../../DATASET.md)*
