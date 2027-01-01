# tony-sha/holm

⭐ 6 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tony-sha/holm) · [官网](https://tony-sha.github.io/holm/) · 个人维护 · 中文 README

**面向 Claude Code/Codex 的本地原生 MCP UI 外壳**

用 SwiftUI + Rust 构建的本地优先 A2UI/MCP UI 外壳：通过零网络本地 stdio MCP 服务器（15 工具白名单）接收编码代理请求，以 44 个原生 SwiftUI 原语渲染可视化画布、拓扑 DAG、瀑布图、结构化决策卡片与代码 diff 浮动面板，结构化 JSON 返回给代理。数据存于 SQLite WAL，支持可选零知识 E2EE 同步与离线单文件 HTML 导出；内置 4 个编码代理工作区。限定 Apple 平台（macOS 15+ Apple silicon 为主，iOS 18+ 伴随项目）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 44 个原生 SwiftUI 原语（ArtifactCanvas/NodeGraph/IntervalTrack/CodeDiff 等），零 WebView
- request_human_decision 双向决策面板，结构化 JSON 直接返回代理
- 确定性纯 Rust A2UI v0.8/0.9/1.0 适配器，目标 IslandSpec IR v1.2
- SQLite WAL 本地存储、可选零知识 E2EE、离线单文件 HTML

## 适用场景

- 编码代理执行风险操作前弹出原生确认与参数表单面板
- 本地可视化查看代理产出的架构图、执行瀑布与代码 diff
- 在 Kanban 收件箱与知识卡片中管理代理投递的任务与资料

## 场景标签

 · 领域:AI 开发工具/MCP UI

## 证据(README 行号)

> L28: **Holm** (*Old Norse for "small island"*) is a **local-first, Apple-first native A2UI & MCP UI shell** built with *
> L114: Holm v1.3.0 turns your local Mac app into a zero-network native UI surface for external AI coding agents:
> L119: - **Strict 15-Tool Whitelist & Official MCP Registry (`server.json`)**: `holm mcp` exposes **15 tools** (6 read-on

## 星数曲线

```mermaid
xychart-beta
    title "tony-sha/holm 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-28 4 → 2027-01-01 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3dfda71b0b81` · [字段定义](../../DATASET.md)*
