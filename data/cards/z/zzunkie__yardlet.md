# zzunkie/yardlet

⭐ 48 · Swift · MIT · 推送 2026-11-29 · [GitHub](https://github.com/zzunkie/yardlet) · [官网](https://yardlet.app) · 个人维护

**原生 Mac 应用：一窗并行运行多个 coding agent CLI**

Yardlet 是一个 Swift/SwiftUI 编写的原生 macOS 应用，把 Codex、Claude Code、OpenCode、Cursor Agent、Antigravity CLI 等 agent CLI 汇集到一个窗口的项目与任务视图中共用侧边栏、对话、编辑器与审批卡片。默认不侵入 agent：不加 hooks、不包装命令、不写入 agent 配置，会话留在各 agent 自己的存储，可随时退出或卸载恢复原状。支持每 provider 多账号与配额查看、token 用量统计、diff 审查、MCP 连接器、内置浏览器、模拟器投屏、远程 Mac 任务跟随。需 macOS 15+ 且至少装好一个已登录的 agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent CLI 同窗并行，共享界面但保留各自登录与会话
- 默认零侵入：无 hooks/包装器，卸载后 agent 环境不变
- 内置 MCP 服务器连接 Gmail/Calendar/Drive/GitHub/Slack 等服务
- 内置 Chromium 浏览器面板与 iOS 模拟器/Android 模拟器投屏

## 适用场景

- 在多个 agent 与多个账号之间并行处理编码任务
- 统一查看各任务的 diff、PR checks 与 token 用量
- 同一窗口里审查 agent 驱动的浏览器与移动模拟器操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Lightweight, non-intrusive, yet versatile ADE. Yardlet is a native macOS app that runs the real agent
> L19: 0.11.10 on an M1 Pro MacBook Pro with macOS 15.6, November 2026). It does not replace the agents or
> L80: - At least one agent CLI installed and signed in, for example `codex` or `claude`. Yardlet uses the

## 星数曲线

```mermaid
xychart-beta
    title "zzunkie/yardlet 星数(近 16 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-01"]
    y-axis "stars" 15 --> 51
    line [24, 28, 27, 28, 18, 35, 36, 35, 36, 37, 43, 45, 46, 47, 48, 48]
```

2026-10-29 24 → 2026-12-01 48（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3502b220f403` · [字段定义](../../DATASET.md)*
