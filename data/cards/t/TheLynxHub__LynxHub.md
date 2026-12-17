# TheLynxHub/LynxHub

⭐ 428 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/TheLynxHub/LynxHub) · [官网](https://LynxHub.app) · 组织维护

**本地 AI 工具统一管理桌面工作台：终端+浏览器+插件**

基于 Electron 的跨平台桌面应用，把运行本地 AI 工具所需的终端、Git 仓库、虚拟环境和浏览器 WebUI 整合进多标签界面：每个工具保留独立安装目录、启动参数、PTY shell 与 Chromium 视图。核心机制包括 node-pty/xterm.js 终端（OSC 序列命令跟踪）、自动扫描终端输出中的本地 WebUI 地址并在内嵌浏览器打开、模块/扩展双层插件系统，以及带安装器与 Git 管理的工具卡片库。Windows/Linux/macOS 提供安装包，需自装 Git。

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

- 内嵌终端自动检测本地 WebUI 地址并跳转到同标签浏览器视图
- 工具卡片支持引导式安装、Git 分支管理与启动参数预设
- Modules/Extensions 双层插件系统，官方提供 Python venv 管理与硬件监控扩展
- 37 种内置语言包与 RTL 布局支持

## 适用场景

- 在一处安装、启动并管理多个本地 AI 工具的 WebUI
- 运行模型时在同一标签内查看服务日志与操作界面
- 通过插件为工作台添加自定义工具目录与界面

## 场景标签

 · 领域:AI 工具管理/开发者桌面工具

## 证据(README 行号)

> L5: **Cross-platform desktop workspace for local AI tools, built with an integrated terminal, embedded browser, and plug
> L16: Running local AI tools usually means juggling separate terminal windows, browser tabs, Git repositories, virtual en
> L67: AI WebUIs, coding agents, and utilities live across categorized library pages (`Home`, `Image Generation`, `Text Ge

## 星数曲线

```mermaid
xychart-beta
    title "TheLynxHub/LynxHub 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-17"]
    y-axis "stars" 425 --> 430
    line [426, 427, 426, 427, 429, 428, 428]
```

2026-11-18 426 → 2026-12-17 428（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7aacd98ff73e` · [字段定义](../../DATASET.md)*
