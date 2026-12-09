# kevinelliott/agentmanager

⭐ 43 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/kevinelliott/agentmanager) · [官网](https://kevinelliott.github.io/agentmanager/) · 个人维护

**开发者用的 AI CLI Agent 检测安装更新管理器**

用 Go 编写的 CLI/TUI/库应用，跨 macOS、Linux、Windows 运行，用于检测本机已安装的 AI 开发 CLI 工具（如 Claude Code、Aider、Gemini CLI），从 npm、PyPI、Homebrew 等注册表检查版本更新，并通过 npm、pip、pipx、uv、brew、原生安装包等方式安装目录中的工具。内置目录嵌入二进制，离线即可列出 349 个 agent；提供 Bubble Tea 交互式 TUI、系统托盘后台助手、REST/gRPC API、检测插件机制与 OpenAPI 文档输出。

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

- 自动检测已安装的 AI CLI agent 并比对注册表最新版本
- 内嵌 349 个 agent 的离线目录，支持远程刷新与搜索
- 多安装方式：npm、pip、pipx、uv、Homebrew、原生安装包
- REST 与 gRPC API 及检测插件扩展机制

## 适用场景

- 统一管理机器上多个 AI 编码 CLI 工具的版本与更新
- 新环境批量安装常用 AI agent 工具
- 通过 REST/gRPC API 把 agent 管理集成到其他系统

## 场景标签

 · 领域:开发者工具/AI 工具链管理

## 证据(README 行号)

> L13: A comprehensive CLI/TUI/Library application for detecting, managing, installing, and updating AI development CLI ag
> L21: - **Agent Detection**: Automatically detect installed AI CLI agents (Claude Code, Amp, Aider, GitHub Copilot CLI, G
> L30: - **REST & gRPC APIs**: Expose agent management via HTTP and gRPC for integration

## 星数曲线

```mermaid
xychart-beta
    title "kevinelliott/agentmanager 星数(近 10 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 38 --> 44
    line [39, 40, 41, 40, 41, 40, 41, 42, 43, 43]
```

2026-11-10 39 → 2026-12-09 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `58cccdff9a37` · [字段定义](../../DATASET.md)*
