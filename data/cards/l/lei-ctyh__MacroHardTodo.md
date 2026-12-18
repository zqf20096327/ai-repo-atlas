# lei-ctyh/MacroHardTodo

⭐ 56 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/lei-ctyh/MacroHardTodo) · [官网](https://lei-ctyh.github.io/MacroHardTodo/) · 个人维护 · 中文 README

**本地优先的开源待办应用：微软 To Do 一键迁移与 AI Agent 接入**

以 Tauri v2 + React + Rust（桌面）、Expo/React Native（移动）构建的任务管理应用，覆盖待办、日历事件、月/周/日程视图、子任务、提醒、重复规则（含中国法定调休）、桌面小组件等。数据全部本地存储，通过任意 WebDAV 服务器（坚果云/Nextcloud 等）做跨设备同步，内置只读直连 Microsoft Graph 的四步迁移向导导入微软 To Do 数据。AI 部分：独立的 MCP 服务器包与 todo CLI，让外部 AI Agent 经 WebDAV 读写任务；本体不依赖 AI 即可完整使用。提供 Windows/macOS/Linux/Android/iOS 安装包，中英双语。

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

- 一键迁移向导：直连 Microsoft Graph 只读导入清单、任务、步骤、提醒、重复规则
- 本地优先存储 + 任意 WebDAV 服务器跨设备同步（LWW 合并、墓碑删除）
- AI Agent Bridge：stdio/HTTP 的 MCP 服务器与 CLI，供 Claude Code、Cursor 等操作任务
- 44 原创矢量壁纸与主题、中国农历/法定调休、中英双语

## 适用场景

- 把微软 To Do 的清单和任务完整搬到本地自主掌控的应用
- 桌面与手机之间通过坚果云/NAS 等 WebDAV 同步任务
- 让 Claude Code、Cursor 等 AI Agent 帮忙管理和批量操作待办任务

## 场景标签

 · 领域:效率/任务管理

## 证据(README 行号)

> L4:  An open-source alternative to Microsoft To Do.
> L79: - **Local-First Forever**: All tasks, attachments, avatars, and custom wallpapers live directly on your device — in
> L80: - **Desktop + Mobile + AI Agents**: Share one domain core (`@macrohard-todo/core`) across Windows, macOS, Linux, An
> L121: - **AI Agent Bridge (CLI & MCP)**: Standalone `macrohard-todo-mcp` package (`apps/agent-bridge`) exposing `macroha

## 星数曲线

```mermaid
xychart-beta
    title "lei-ctyh/MacroHardTodo 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 8 --> 60
    line [12, 16, 18, 20, 24, 27, 29, 31, 33, 35, 36, 56]
```

2026-12-03 12 → 2026-12-18 56（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `765131d596da` · [字段定义](../../DATASET.md)*
