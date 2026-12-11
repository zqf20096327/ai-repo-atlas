# kevinelliott/agentmanager

⭐ 43 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/kevinelliott/agentmanager) · [官网](https://kevinelliott.github.io/agentmanager/) · 个人维护

**检测、安装与管理 AI Agent CLI 工具的 CLI/TUI 应用**

用 Go 编写的 CLI/TUI/库三形态工具，用于检测、安装、更新和管理 AI 开发 CLI Agent，覆盖 macOS/Linux/Windows。内置含 389 个 agent 的离线目录，支持 npm、pip、pipx、uv、Homebrew、原生安装包等多种安装方式，并行版本检查可同时运行数十个 agent 的更新检测。另提供系统托盘后台助手、REST/gRPC 管理 API、插件机制与桌面应用。检测缓存默认 1 小时，可强制刷新。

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

- 内置 389 个 agent 的离线目录，安装后无需联网即可列出
- 支持 npm/pip/pipx/uv/Homebrew/原生安装包等安装方式
- 并行版本检查与 REST/gRPC 管理接口
- 附带托盘后台助手与桌面应用（DMG/zip 分发）

## 适用场景

- 统一管理机器上多个 AI CLI Agent 的版本与更新
- 在 CI 或离线环境中查询可用的 agent 目录
- 通过 REST/gRPC API 集成 agent 管理能力

## 场景标签

 · 领域:开发者工具/Agent 生态管理

## 证据(README 行号)

> L13: A comprehensive CLI/TUI/Library application for detecting, managing, installing, and updating AI development CLI ag
> L21: - **Agent Detection**: Automatically detect installed AI CLI agents (Claude Code, Amp, Aider, GitHub Copilot CLI, G
> L235: The catalog ships with **389 agents**, embedded in the binary and refreshable from the

## 星数曲线

```mermaid
xychart-beta
    title "kevinelliott/agentmanager 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-11"]
    y-axis "stars" 38 --> 44
    line [39, 40, 41, 40, 41, 40, 41, 42, 43, 43]
```

2026-11-12 39 → 2026-12-11 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `7cb56965f9bb` · [字段定义](../../DATASET.md)*
