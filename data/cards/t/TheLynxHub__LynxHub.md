# TheLynxHub/LynxHub

⭐ 428 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/TheLynxHub/LynxHub) · [官网](https://LynxHub.app) · 组织维护

**给本地 AI 工具用户的一体化终端/浏览器桌面工作台**

基于 Electron 的跨平台桌面应用，将本地 AI 工具的运行管理集中到标签式界面：每张工具卡片配独立安装目录、启动参数、node-pty 终端与内嵌 Chromium 浏览器视图，自动从启动日志中识别 WebUI 地址并在同标签页打开。提供命令追踪（OSC 633/133）、Git 仓库管理、可视化启动参数配置、模块/扩展插件系统（含 Python venv 管理、硬件监控等官方扩展）、37 种语言包与便携版支持。Windows/Linux/macOS 提供安装包与便携版，需先安装 Git（Windows 另需 PowerShell 7+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每工具独立的 PTY 终端 + 内嵌 Chromium WebUI，日志中自动识别本地 WebUI 地址
- 可视化启动参数配置与预设、Git 分支/提交管理、模块与扩展插件体系
- QuickWeb 全局浮动浏览器窗口（Alt+W 唤起，可隔离沙箱会话）
- 37 种语言包、RTL 支持、Windows/Linux 便携版数据目录内置

## 适用场景

- 在同一界面安装、启动并浏览多个本地 AI 工具的 WebUI
- 管理本地 AI 仓库的克隆、分支切换与更新
- 用插件机制为工具目录扩展安装器与参数方案
- 长期跑模型下载/服务时保留终端会话与崩溃恢复

## 场景标签

 · 领域:开发工具/AI 工具管理

## 证据(README 行号)

> L5: **Cross-platform desktop workspace for local AI tools, built with an integrated terminal, embedded browser, and plug
> L16: Running local AI tools usually means juggling separate terminal windows, browser tabs, Git repositories, virtual en
> L57: ## AI Tools and Launch Control

## 星数曲线

```mermaid
xychart-beta
    title "TheLynxHub/LynxHub 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-16"]
    y-axis "stars" 425 --> 430
    line [426, 427, 426, 427, 429, 428, 428]
```

2026-11-17 426 → 2026-12-16 428（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `7721f800ffd2` · [字段定义](../../DATASET.md)*
