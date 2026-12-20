# kevinelliott/agentmanager

⭐ 47 · Go · MIT · 推送 2026-12-14 · [GitHub](https://github.com/kevinelliott/agentmanager) · [官网](https://kevinelliott.github.io/agentmanager/) · 个人维护

**检测、安装、管理 AI Agent CLI 工具的跨平台终端应用**

用 Go 编写的 CLI/TUI/Library 应用，用于检测、管理、安装与更新 AI 开发类 CLI 工具：内置含 429 个条目的目录（二进制内嵌，离线可用），支持 npm/pip/pipx/uv/Homebrew/原生安装包等多种安装方式，并行执行版本检查，提供 REST 与 gRPC API、Bubble Tea 交互界面、系统托盘后台助手与桌面应用窗口。检测结果默认缓存 1 小时，支持插件扩展检测逻辑。跨 macOS、Linux、Windows 平台。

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

- 内嵌 429 个 Agent 的离线目录，安装后即可使用
- 支持 npm、pip、pipx、uv、Homebrew、原生安装包等多种安装方式
- 并行版本检查，提供 REST 与 gRPC API 集成
- 附带系统托盘后台助手与桌面应用

## 适用场景

- 统一管理机器上安装的多款 AI CLI 工具并检查更新
- 浏览目录查找并安装新的 AI Agent CLI
- 通过托盘助手接收工具更新通知

## 场景标签

 · 领域:开发者工具/AI 工具管理

## 证据(README 行号)

> L13: A comprehensive CLI/TUI/Library application for detecting, managing, installing, and updating AI development CLI ag
> L21: - **Agent Detection**: Automatically detect installed AI CLI agents (Claude Code, Amp, Aider, GitHub Copilot CLI, G
> L235: The catalog ships with **429 agents**, embedded in the binary and refreshable from the

## 星数曲线

```mermaid
xychart-beta
    title "kevinelliott/agentmanager 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 39 --> 48
    line [40, 41, 40, 41, 42, 43, 44, 45, 47, 47]
```

2026-11-21 40 → 2026-12-20 47（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `32401365d185` · [字段定义](../../DATASET.md)*
