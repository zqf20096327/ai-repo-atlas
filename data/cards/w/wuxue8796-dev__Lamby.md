# wuxue8796-dev/Lamby

⭐ 4 · Rust · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/wuxue8796-dev/Lamby) · 个人维护 · 中文 README

**面向个人的本地桌宠应用，含专注计时与 AI Agent 完成提醒**

基于 Tauri 2 + Rust + React + SQLite 的本地桌面应用，包含三部分：桌角陪伴宠物（双形态切换、打字联动）、任务级专注计时（全屏休息遮罩、会议免打扰、喝水提醒），以及 AI Agent 任务完成与审批冒泡提醒——设置页接入 Claude Code / Codex / Gemini，自动监听 Herdr 终端 Agent 状态，并提供 lamby-notify 命令行供任意脚本触发气泡。数据全部存本机 SQLite，无联网请求与遥测；macOS 提供 DMG，Windows 提供 NSIS 安装包，也可从源码构建（需 Node.js 22+、pnpm、Rust）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 接入 Claude Code / Codex / Gemini 的任务完成与审批冒泡提醒，保留最近 30 条历史
- lamby-notify 命令行脚本供任意脚本、CI 或 AI 工具触发气泡通知
- 专注计时由 Rust 后端驱动，支持全屏休息遮罩与强制锁屏
- 零联网请求与遥测，本地 SQLite WAL 存储，跨应用打字权限源码可审计

## 适用场景

- 写代码时不再切窗口查看 Claude Code 等 Agent 是否完成任务
- 把待办、番茄钟、喝水提醒收进一个桌角小工具
- 长时间专注后强制全屏休息保护
- 离线管理待办、农历纪念日与固定习惯打卡

## 场景标签

 · 领域:效率工具/桌面应用

## 证据(README 行号)

> L6: > A local-first, low-distraction desktop companion pet built with **Tauri 2 + Rust + React + SQLite** — **5.9 MB DMG
> L44: - **极致轻量、纯本地零上报**：macOS 安装包仅 **5.9 MB**（`.app` 仅 **10.22 MiB**），Windows 仅 **3.8 MB**；数据全部存在本机 SQLite，无需注册账号，不上传任何隐私
> L56: - **四大生态一键接入**：设置页支持一键无损接入 **Claude Code**（`Stop` 完成 + `Notification` 等待确认）、**Codex**、**Gemini (Antigravity)**，并自动监

## 星数曲线

```mermaid
xychart-beta
    title "wuxue8796-dev/Lamby 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-08"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-08 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `937269bda6cb` · [字段定义](../../DATASET.md)*
