# lei-ctyh/MacroHardTodo

⭐ 113 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lei-ctyh/MacroHardTodo) · [官网](https://lei-ctyh.github.io/MacroHardTodo/) · 个人维护 · 中文 README

**本地优先的任务管理器，可从 Microsoft To Do 一键迁移**

开源跨平台任务管理器，覆盖 Windows/macOS/Linux/Android/iOS。功能包括每日规划（My Day、任务滚动）、周视图时间线拖排、桌面与安卓小组件、Markdown 笔记、农历与法定工作日重复规则。数据本地存储并提供 21 天自动备份，跨设备同步走用户自选的 WebDAV 服务器（Nextcloud、坚果云、NAS 等）。内置 Microsoft To Do 只读授权导入向导，保留完成状态、步骤与重复规则。开启 WebDAV 后，可通过 MCP 与 CLI 让 AI 客户端读取和批量更新任务，删除任务或新建清单前需确认。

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

- Microsoft To Do 一键导入向导，含内置 client ID 免应用注册
- 本地存储 + 自选 WebDAV 服务器同步，21 天自动本地备份
- MCP/CLI 桥接，Claude、Cursor、Codex 可读写任务
- 周视图拖排、桌面/安卓小组件、农历与法定工作日规则

## 适用场景

- 微软宣布停用 To Do 应用后迁移既有清单
- 跨手机与电脑同步任务且数据留在自己设备上
- 让 AI 客户端通过 MCP 批量整理待办清单

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5:  A free, open-source task manager for desktop and mobile. Bring your lists, plan your day as usual, and keep your da
> L50: - **AI tools via MCP & CLI.** With WebDAV enabled, Claude, Cursor, or Codex can read and batch-update tasks. The br
> L165: Desktop uses Tauri v2, React, and Rust. Mobile uses Expo / React Native. The AI bridge uses Node.js. All three sha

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4b2ba1e9afef` · [字段定义](../../DATASET.md)*
