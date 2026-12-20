# nsgo-dev/nsgo-agio

⭐ 18 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/nsgo-dev/nsgo-agio) · [官网](https://nsgo.dev/agio/) · 组织维护 · 中文 README

**NSGo 应用的 agent 核心：运行编程 agent 并在手机/桌面展示**

以 Go 库与应用两种形态提供：库内含各 agent CLI 的驱动、在 macOS/Windows/Linux 上运行它们的 host、跨进程与手机的 wire 协议，以及手机与桌面视图；应用形态（cmd/agio）提供任务管理、agent 与模型设置、通知与自动更新。支持单进程或 server/client 两种运行方式，agent 以用户自己的登录凭据在 PATH 上运行；服务端模式要求部署在私有网络并使用 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 库内提供各 agent CLI 驱动、host、wire 协议与手机/桌面视图的统一 API
- 支持单进程运行或 server/client 分离部署（如经 SSH 会话）
- 应用形态含任务管理、模型设置、通知与自动更新
- 提供 arm64/x64 的 macOS、Windows、Linux 安装包

## 适用场景

- 在其他 NSGo 应用中嵌入编程 agent 的运行环境
- 通过手机或桌面客户端查看远程服务器上 agent 的工作
- 在同一界面管理多个编程 agent 的任务与模型设置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15:  The agent core of NSGo apps: run coding agents (pi, Codex, Claude Code, OpenCode, Grok Build, Antigravity, Kiro, M
> L21: - **A library.** Other NSGo apps build their own development environments on it: drivers for each agent CLI, a host

## 星数曲线

```mermaid
xychart-beta
    title "nsgo-dev/nsgo-agio 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-10 15 → 2026-12-20 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `9bda112e5345` · [字段定义](../../DATASET.md)*
