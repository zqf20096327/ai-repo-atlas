# nsgo-dev/nsgo-agio

⭐ 18 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/nsgo-dev/nsgo-agio) · [官网](https://nsgo.dev/agio/) · 组织维护 · 中文 README

**为 NSGo 应用提供运行 coding agent 并在手机/桌面展示其输出的核心库**

Agio 以库与应用两种形态提供：库内含各 agent CLI 的驱动、可在 macOS/Windows/Linux 运行它们的主机、跨进程与手机访问的 wire 协议及手机/桌面视图，统一在一个中立 API 之后；应用形态（cmd/agio）在独立窗口演示该核心，提供项目任务管理、agent 与模型设置、配色、通知和自动更新。单进程内运行，也可作 server 及其 client 使用；agent 以用户自身登录凭据在 PATH 上运行。MIT 许可，Go 1.27。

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

- 为 pi、Codex、Claude Code、CodeBuddy Code 等多个 agent CLI 提供驱动
- 提供 host.Host 单进程运行与 wire.ListenAndServe 服务器两种运行模式
- 提供手机与桌面的对话视图（chatview），跨平台 arm64/x64 发行包并自动更新
- 以 Go 库（go get）与应用（release 下载）两种方式分发

## 适用场景

- 在自己的开发环境应用中嵌入 coding agent 的运行与展示能力
- 在手机或另一进程上查看和操作本机运行的 coding agent 会话
- 搭建带 token 鉴权的 agent 服务器供私有网络内客户端访问

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11:  The agent core of NSGo apps: run coding agents (pi, Codex, Claude Code, OpenCode, Grok Build, Antigravity, Kiro, M
> L17: - **A library.** Other NSGo apps build their own development environments on it: drivers for each agent CLI, a host

## 星数曲线

```mermaid
xychart-beta
    title "nsgo-dev/nsgo-agio 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-10 15 → 2026-12-21 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `57116fe46bd7` · [字段定义](../../DATASET.md)*
