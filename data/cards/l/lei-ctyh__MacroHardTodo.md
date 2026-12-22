# lei-ctyh/MacroHardTodo

⭐ 67 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lei-ctyh/MacroHardTodo) · [官网](https://lei-ctyh.github.io/MacroHardTodo/) · 个人维护 · 中文 README

**开源本地优先待办应用，支持微软 To Do 一键迁移与 AI 助手接入**

基于 Tauri v2（桌面）与 Expo/React Native（移动端）的待办事项应用，覆盖 Windows/macOS/Linux/Android/iOS。核心功能包括 My Day、计划分组、提醒与步骤拆分、桌面小组件、WebDAV 自选服务器同步（如 Nextcloud）。提供从 Microsoft To Do 的迁移向导（需 Entra client ID）。AI 部分通过 MCP 与 CLI 桥接让 AI 客户端读写 WebDAV 数据，README 中为可选步骤，非本地使用必需。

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

- Microsoft To Do 迁移向导（Entra client ID 导入列表）
- WebDAV 自选服务器同步与本地优先存储
- MCP/CLI 桥接供 AI 客户端读写任务数据
- 跨平台安装包：NSIS/dmg/AppImage/deb/APK/IPA

## 适用场景

- 从 Microsoft To Do 迁移列表到本地/自托管方案
- 多设备间通过自选 WebDAV 服务器同步任务
- 让支持 MCP 的 AI 助手管理我的待办

## 场景标签

 · 领域:效率工具/任务管理

## 证据(README 行号)

> L3:  An open-source alternative to Microsoft To Do. Keep your lists offline and sync them through a WebDAV server you ch
> L16:  AI Bridge CLI & MCP
> L96: 4. **Connect an AI assistant.** Once sync is working, follow the AI quick start. The bridge reads and writes your r

## 星数曲线

```mermaid
xychart-beta
    title "lei-ctyh/MacroHardTodo 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 7 --> 72
    line [12, 16, 18, 20, 24, 27, 29, 31, 33, 35, 36, 56, 64, 66, 67]
```

2026-12-03 12 → 2026-12-22 67（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1791831d68fc` · [字段定义](../../DATASET.md)*
