# zsyu9779/dsh-desktop

⭐ 13 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/zsyu9779/dsh-desktop) · [官网](https://zsyu9779.github.io/dsh-desktop/) · 个人维护

**DeepSeek Harness 的跨平台原生桌面客户端与启动器**

基于 Go 与 Wails 的非官方桌面壳，将官方 @deepseek-ai/dsh Web UI 封装为 macOS/Windows/Linux 原生窗口。自身不实现 Harness 功能，而是通过 npm exec 拉取固定版本的官方 npm 包启动本地 Web 服务，并提供端口选择、子进程树清理、日志查看、应用本体自动更新与局域网手机扫码远程。依赖 Node.js 24.x/26.x，首次启动需经 npm 下载上游包，发布包未做代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Wails 原生窗口封装官方 DSH Web UI，不重新实现 Harness
- 自动启动固定版本 @deepseek-ai/dsh 并在退出时清理 npm→pnpm→node→dsh 进程树
- 局域网手机扫码远程：一次性配对码、自签名 HTTPS 直连，不经云端中继
- 应用本体支持从 GitHub Releases 自动更新，失败可回滚旧版本

## 适用场景

- 在 macOS/Windows/Linux 上减少命令行步骤直接启动 DeepSeek Harness
- 需要自动管理 DSH 后台进程生命周期与启动日志
- 同一 Wi-Fi 下用手机浏览器操控电脑上正在运行的 Harness

## 场景标签

 · 领域:AI 工具桌面客户端/基础设施

## 证据(README 行号)

> L9: DeepSeek Harness Desktop 是一个开源、跨平台的 DeepSeek Harness 桌面客户端。它使用 Go 和 Wails 将官方 `@deepseek-ai/dsh` Web UI 封装为原生窗口，为 DS
> L23: DeepSeek Harness Desktop 是 DeepSeek Harness 的桌面启动器和原生容器，也可以理解为一个非官方 DSH GUI 客户端。它不重新实现 Harness，而是启动固定版本的官方 npm 包，并在
> L41: DeepSeek Harness 的对话、模型、插件、会话和设置能力均由上游项目提供。本项目只负责桌面容器、启动流程和子进程生命周期。

## 星数曲线

```mermaid
xychart-beta
    title "zsyu9779/dsh-desktop 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-11-30 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `046e2d4c034b` · [字段定义](../../DATASET.md)*
