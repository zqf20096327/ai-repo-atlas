# lei-ctyh/MacroHardTodo

⭐ 101 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lei-ctyh/MacroHardTodo) · [官网](https://lei-ctyh.github.io/MacroHardTodo/) · 个人维护 · 中文 README

**本地优先的开源待办应用，替代 Microsoft To Do 并支持 AI MCP 接入**

覆盖 Windows/macOS/Linux/Android/iOS 的待办与日程管理器：提供 My Day/Planned/分组列表、周历时间线拖排、桌面与 Android 小组件、Markdown 笔记、21 天本地自动备份，数据存于本地并经自建 WebDAV 服务器跨设备同步。支持从 Microsoft To Do 登录账户一键导入列表；通过 MCP 服务器（npm 包 macrohard-todo-mcp）与 CLI 供 AI 客户端读取和批量更新任务，删除任务/创建列表前需确认。桌面端基于 Tauri v2，移动端基于 Expo/React Native。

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

- 本地优先存储 + 自建 WebDAV 跨设备同步，21 天自动本地备份
- 从 Microsoft To Do 登录账户导入既有列表
- MCP 服务器与 CLI 供 Claude/Cursor/Codex 等客户端读写任务，删除前确认
- 周历时间线拖排、农历日期与法定工作日重复、桌面/Android 小组件

## 适用场景

- 把 Microsoft To Do 的任务清单迁移到自己可控的存储
- 在无云服务商依赖的多设备间同步待办
- 让 AI 客户端代为批量整理和更新任务

## 场景标签

 · 领域:效率/个人任务管理

## 证据(README 行号)

> L3:  An open-source Microsoft To Do alternative. Keep your lists locally, sync through your own WebDAV server, and use d
> L30: - **AI tools via MCP & CLI.** Connect Claude, Cursor, or Codex with `npx -y macrohard-todo-mcp` to read and batch-u
> L28: - **Local storage & WebDAV sync.** Saves data on your device with 21 days of automatic local backups, and syncs acr

## 星数曲线

```mermaid
xychart-beta
    title "lei-ctyh/MacroHardTodo 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 106
    line [12, 16, 18, 20, 24, 27, 29, 31, 33, 35, 36, 56, 64, 66, 67, 81, 91, 95, 98, 98]
```

2026-12-03 12 → 2026-12-27 98（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `42c64d4f9ffb` · [字段定义](../../DATASET.md)*
