# lei-ctyh/MacroHardTodo

⭐ 113 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lei-ctyh/MacroHardTodo) · [官网](https://lei-ctyh.github.io/MacroHardTodo/) · 个人维护 · 中文 README

**从 Microsoft To Do 一键迁移数据的本地优先任务管理器**

面向 Microsoft To Do 用户的开源任务管理器，提供 My Day、周历时间轴、桌面/Android 小组件、Markdown 笔记、农历与法定工作日循环等日程功能；数据本地存储并支持任意 WebDAV 服务器（Nextcloud、坚果云、NAS 等）同步，含 21 天自动本地备份。桌面端基于 Tauri v2（Rust+React），移动端为 Expo/React Native。启用 WebDAV 后可通过 MCP/CLI 让 Claude、Cursor、Codex 读取并批量更新任务，删除前需确认。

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

- 桌面端一键导入 Microsoft To Do 列表（保留完成状态、步骤、星标、循环规则）
- 任意 WebDAV 服务器跨设备同步，21 天自动本地备份
- MCP/CLI 桥接：Claude/Cursor/Codex 可读写任务，删除与建列表需确认
- 覆盖 Windows/macOS/Linux/Android/iOS，含周历拖排与桌面小组件

## 适用场景

- 把多年积累的 Microsoft To Do 列表迁移到本地自主存储
- 用自有 WebDAV（坚果云/NAS）在手机与电脑间同步任务
- 让 AI 助手通过 MCP 批量整理和更新任务清单

## 场景标签

 · 领域:效率/任务管理

## 证据(README 行号)

> L46: - **Daily planning.** Plan Today and Tomorrow, roll over unfinished tasks, mix folders and lists in the sidebar, an
> L49: - **Local storage & WebDAV sync.** Saves data on your device with 21 days of automatic local backups, and syncs acr
> L50: - **AI tools via MCP & CLI.** With WebDAV enabled, Claude, Cursor, or Codex can read and batch-update tasks. The br

## 星数曲线

```mermaid
xychart-beta
    title "lei-ctyh/MacroHardTodo 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 123
    line [12, 16, 18, 20, 24, 27, 29, 31, 33, 35, 36, 56, 64, 66, 67, 81, 91, 95, 98, 101, 108, 110, 113]
```

2026-12-03 12 → 2027-01-01 113（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2904f29024b0` · [字段定义](../../DATASET.md)*
