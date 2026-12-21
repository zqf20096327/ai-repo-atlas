# lei-ctyh/MacroHardTodo

⭐ 66 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/lei-ctyh/MacroHardTodo) · [官网](https://lei-ctyh.github.io/MacroHardTodo/) · 个人维护 · 中文 README

**本地优先的开源 Microsoft To Do 替代品，带 AI 代理接入**

以 Tauri v2（桌面）+ Expo/React Native（移动）+ Node CLI/MCP（AI 代理）构建的跨平台待办与日历应用，共享同一领域核心包。数据全部本地存储，通过任意 WebDAV 服务器做跨设备同步（LWW 合并、墓碑删除）；内置 Microsoft Graph 只读迁移向导，一键导入既有列表、任务、步骤、提醒等。另提供独立 MCP 服务与 CLI 包，供外部 AI 代理读写任务数据。提供 Windows/macOS/Linux/Android/iOS 安装包，中英双语界面。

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

- 本地优先存储，WebDAV 跨设备同步（按实体时间戳合并、墓碑删除）
- Microsoft To Do 一键迁移向导（只读直连 Microsoft Graph，sourceId 去重）
- AI Agent Bridge：独立 macrohard-todo-mcp 包（stdio & HTTP）与 todo CLI
- 中英双语、拼音/首字母搜索、中国法定调休工作日 recurrence 与农历

## 适用场景

- 把 Microsoft To Do 的任务列表迁移到本地自管理的数据存储
- 在多台设备间经坚果云/Nextcloud 等 WebDAV 同步任务与附件
- 让 Claude Code 等 AI 代理经 MCP 读取和操作待办事项

## 场景标签

 · 领域:效率工具/任务管理

## 证据(README 行号)

> L77: Built as a TypeScript monorepo with **Tauri v2 + React + Rust** (Desktop), **Expo / React Native** (Mobile), and a 
> L79: - **Local-First Forever**: All tasks, attachments, avatars, and custom wallpapers live directly on your device — in
> L122: - **AI Agent Bridge (CLI & MCP)**: Standalone `macrohard-todo-mcp` package (`apps/agent-bridge`) exposing `macroha

## 星数曲线

```mermaid
xychart-beta
    title "lei-ctyh/MacroHardTodo 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 7 --> 71
    line [12, 16, 18, 20, 24, 27, 29, 31, 33, 35, 36, 56, 64, 66, 66]
```

2026-12-03 12 → 2026-12-21 66（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9033adfa8e78` · [字段定义](../../DATASET.md)*
