# braces157/discodex

⭐ 10 · Rust · 推送 2026-12-26 · [GitHub](https://github.com/braces157/discodex) · 个人维护

**Windows 托盘工具：跟踪 AI 编码代理的运行状态、通知与用量分析**

面向 Windows 的本地托盘应用，读取本地 AI 编码代理的会话日志并展示运行进度、等待输入状态与完成通知；通过顶部悬浮 HUD、GPUI 弹窗与 Workbench 窗口查看会话历史、缓存节省与估算 API 成本。支持双 Discord Rich Presence 展示，内置预算比较与 17 种 harness 的用量统计；全部数据处理在本地完成，无账号与遥测，发布前剥离会话内容与路径。提供 GitHub release 的单文件 exe，也可用 Rust 1.89+ 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 43 个 provider 目标：23 个富会话适配器 + 19 个焦点应用检测 + 1 个 activity-only 适配器
- 本地会话日志与 SQLite 存储的用量/成本统计，按 24h/7d/30d/全部周期展示
- 可脚本化 CLI：--stats、--live --json、--projects --json、--sessions --json
- 隐私设计：剥离对话内容、路径与命令，Reasoning 标题需显式 opt-in

## 适用场景

- 同时运行多个 AI 编码代理时统一查看谁在跑、谁需要输入
- 统计各代理过去一周的 token 用量与折算 API 成本
- 在 Discord 展示当前正在使用的 AI 编码工具状态
- 代理删除日志后仍保留本地会话历史记录

## 场景标签

 · 领域:开发者工具/AI 编码代理监控

## 证据(README 行号)

> L19: Discodex is a Windows tray app for following AI coding agents. Hover at the top of your screen to check progress, s
> L53: > **Codex** (including `.jsonl.zst` archives) &middot; **Claude Code** &middot; **Google Antigravity** &middot; **D
> L78: Discodex pairs **rich local session adapters** (reading structured local logs and SQLite stores) with **focused-app

## 星数曲线

```mermaid
xychart-beta
    title "braces157/discodex 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `79642a345df0` · [字段定义](../../DATASET.md)*
