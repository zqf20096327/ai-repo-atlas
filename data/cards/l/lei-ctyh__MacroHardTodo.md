# lei-ctyh/MacroHardTodo

⭐ 101 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lei-ctyh/MacroHardTodo) · [官网](https://lei-ctyh.github.io/MacroHardTodo/) · 个人维护 · 中文 README

**开源本地优先的待办事项应用，支持 Microsoft To Do 迁移与 AI 工具接入**

跨平台待办事项应用，覆盖 Windows、macOS、Linux、Android、iOS，提供 My Day、计划视图、分组列表、周历时间线、桌面/安卓小组件与中文农历日程。数据本地存储并提供 21 天自动备份，可通过任意 WebDAV 服务器跨设备同步；支持登录 Microsoft 账户导入既有清单。通过 MCP 服务器（npx macrohard-todo-mcp）与 CLI 让 AI 客户端读取和批量更新任务，删除/建表前需确认。桌面端基于 Tauri v2，移动端基于 Expo/React Native。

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

- 一键导入 Microsoft To Do 既有清单
- 本地存储 + 任意 WebDAV 服务器同步（Nextcloud/坚果云/NAS）
- MCP 服务器与 CLI 供 AI 客户端读写任务，删除操作需确认
- 桌面与 Android 小组件、周历拖拽排程、中文农历与法定工作日循环

## 适用场景

- 从 Microsoft To Do 迁移到本地优先的任务管理
- 通过自建 WebDAV 服务器在多设备间同步任务
- 让 Claude/Cursor/Codex 等 AI 客户端批量整理任务

## 场景标签

 · 领域:效率工具/任务管理

## 证据(README 行号)

> L3:  An open-source Microsoft To Do alternative. Keep your lists locally, sync through your own WebDAV server, and use d
> L30: - **AI tools via MCP & CLI.** Connect Claude, Cursor, or Codex with `npx -y macrohard-todo-mcp` to read and batch-u

## 星数曲线

```mermaid
xychart-beta
    title "lei-ctyh/MacroHardTodo 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 4 --> 109
    line [12, 16, 18, 20, 24, 27, 29, 31, 33, 35, 36, 56, 64, 66, 67, 81, 91, 95, 98, 101, 101]
```

2026-12-03 12 → 2026-12-29 101（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7479615b8d91` · [字段定义](../../DATASET.md)*
