# OneNoted/taskers

⭐ 19 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/OneNoted/taskers) · 个人维护

**面向 agent 密集终端工作的 Linux 平铺式工作区应用**

基于 Rust 的 Linux 终端工作区应用：以顶层工作区窗口（平铺画布）、窗格、标签页和注意力栏（unread/waiting/error/completed 状态）组织大量终端任务，附带本地 taskersctl CLI 提供通知、浏览器快照与自动化、shell 集成和运行时调试。通过内部 terminal sidecar 实现终端会话持久化，首次启动自动拉取版本匹配的 Ghostty 运行时资产。仅支持 Linux，需 GTK4/libadwaita 与 WebKitGTK 6.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工作区窗口/窗格/标签页三层结构与注意力栏状态分流
- taskersctl CLI 提供通知、浏览器快照、shell 补全等操作接口
- 内部 terminal sidecar 提供终端会话持久化，不可用时回退到新 shell
- 内置 taskers_waiting/done/error 等 shell 助手命令

## 适用场景

- 在多窗口/多窗格中并行管理多个 AI agent 的终端任务
- 通过注意力栏快速分流未读、等待、报错与完成的任务
- 用 taskersctl 在终端内查看浏览器面板状态并做调试

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L3:  A Linux-first terminal workspace for agent-heavy work. Top-level workspace windows, panes, tabs, an attention rail,
> L22: Taskers gives agent-heavy terminal work a native workspace model: top-level
> L34: - Surfaces unread, waiting, error, and completed states through the attention rail so operators can triage quickly.

## 星数曲线

```mermaid
xychart-beta
    title "OneNoted/taskers 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-30 19 → 2026-12-29 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3ebc8e3be06e` · [字段定义](../../DATASET.md)*
