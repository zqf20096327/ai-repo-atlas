# php-programmist/PiWright

⭐ 15 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/php-programmist/PiWright) · [官网](https://github.com/php-programmist/PiWright/releases/latest) · 个人维护

**面向 pi 编码 agent 的开源桌面 GUI 工作台**

为 pi 编码 agent 提供桌面图形界面：将聊天、agent 驱动的看板、git 分支图、Monaco 编辑器与终端集成于一个窗口。基于 Tauri 2，Rust 核心运行在应用进程内，同一二进制同时服务窗口、无头 Web UI 与手机端。支持 Windows/Linux/macOS 及 WSL、SSH 后端（按项目自动检测），提供流式聊天、会话回退与分支、定时提示、Telegram 通知、PIN 保护的手机远程访问。GitLab 面板依赖 glab 且默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 聊天、agent 看板、git 分支图、编辑器与终端集于一窗
- pi 后端支持原生、WSL 与 SSH，按项目自动检测
- agent 可在看板上挑选任务、移动卡片并通过评论汇报
- 会话回退（Rewind）从快照恢复工作目录并生成分支

## 适用场景

- 为编码 agent 提供图形化会话与项目管理界面
- 在手机上通过 PIN 保护的 Web UI 远程查看 agent 进度
- 用看板工作流让 agent 认领并推进开发任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **PiWright** is an open-source desktop GUI for the pi coding agent — a native Windows, Linux and macOS app built on 
> L13: - **Agent-driven kanban** — the agent picks tasks, moves cards, reports via comments
> L62: - Pi backends: native (Windows, Linux, macOS), WSL (Windows only) and SSH (per-project choice, auto-detection)

## 星数曲线

```mermaid
xychart-beta
    title "php-programmist/PiWright 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-26", "2026-12-31"]
    y-axis "stars" 10 --> 16
    line [11, 12, 14, 15, 15]
```

2026-12-02 11 → 2026-12-31 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5f33c0a833bb` · [字段定义](../../DATASET.md)*
