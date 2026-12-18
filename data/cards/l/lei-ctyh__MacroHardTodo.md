# lei-ctyh/MacroHardTodo

⭐ 56 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/lei-ctyh/MacroHardTodo) · [官网](https://lei-ctyh.github.io/MacroHardTodo/) · 个人维护 · 中文 README

**本地优先的 Microsoft To Do 开源替代品，支持迁移/同步/AI 代理接入**

以 Tauri v2 + React（桌面）、Expo/React Native（移动端）构建的跨平台任务管理应用，覆盖 My Day/计划/列表分组等任务流，数据本地存储并提供 JSON/CSV 导入导出与 21 天每日快照。通过 WebDAV（坚果云/Nextcloud 等预设）实现多设备同步，含 LWW 合并与墓碑删除。内置 Microsoft Graph 设备码向导一键迁移既有清单。另提供 macrohard-todo-mcp 包（stdio & HTTP）与 todo CLI，供外部 AI 代理读写任务。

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

- 一键迁移 Microsoft To Do（列表/任务/步骤/提醒/重复规则等字段）
- WebDAV 多设备同步：预设坚果云/Nextcloud，按实体时间戳合并与墓碑删除
- AI Agent Bridge：MCP server（stdio & HTTP）+ todo CLI，桌面/移动端可生成接入配置
- 数据本地优先存储，每日自动快照保留 21 天

## 适用场景

- 从 Microsoft To Do 迁移到本地掌控的待办管理
- 通过坚果云或自建 Nextcloud 在桌面与手机间同步任务
- 让 Claude Code/Cursor 等代理通过 MCP 读取和操作待办事项

## 场景标签

 · 领域:效率工具/任务管理

## 证据(README 行号)

> L4:  An open-source alternative to Microsoft To Do.
> L59: - **Desktop + Mobile + AI Agents**: Share one domain core (`@macrohard-todo/core`) across Windows, macOS, Linux, An
> L99: - **AI Agent Bridge (CLI & MCP)**: Standalone `macrohard-todo-mcp` package (`apps/agent-bridge`) exposing `macrohar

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1b0108a67fdf` · [字段定义](../../DATASET.md)*
