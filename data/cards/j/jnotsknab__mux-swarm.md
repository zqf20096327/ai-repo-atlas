# jnotsknab/mux-swarm

⭐ 11 · C# · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/jnotsknab/mux-swarm) · [官网](https://www.muxswarm.dev) · 个人维护

**面向 .NET 开发者的单二进制多智能体编排运行时**

以单个静态二进制交付的多智能体运行环境：包含 TUI、内嵌 Web 服务器、调度守护进程、原生工具与沙箱驱动。主接口 /agent 为可持续的 lead 会话，可委派专家智能体；另有串行 /swarm 与并发批次 /pswarm 协调模式。支持分层记忆（行为、事实、知识图谱、向量）、可插拔沙箱（裸机/Docker/Podman/gVisor/Kata）、MCP 服务器接入与 SKILL.md 技能系统，通过守护进程按 cron、文件监视或 webhook 触发流水线。模型由用户自备，经订阅登录或 OpenAI 兼容接口接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态二进制含 TUI、Web UI、守护进程与沙箱驱动，跨 Windows/Linux/macOS
- 分层记忆系统与可选深度反思模式，跨会话持久化
- 可插拔沙箱后端，按会话切换并默认拒绝网络
- 内置守护进程按 cron/文件监视/webhook 触发多智能体流水线

## 适用场景

- 让多个专职智能体协同执行研究与编码任务
- 配置定时的多智能体自动化流水线
- 通过 Web UI 远程查看和管理智能体会话
- 在沙箱环境中隔离运行智能体的命令

## 场景标签

`Agent 框架` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L37: - **An OS for agents, in one binary.** TUI, web server, scheduling daemon, native tools, and sandbox drivers ship i
> L43: - **Sign in with the subscriptions you already have.** A bundled proxy signs into Claude, Codex, Kimi, xAI, or Anti
> L107: Mux-Swarm is MCP-native and provider-agnostic. It speaks the OpenAI-compatible API, the Model Context Protocol, th

## 星数曲线

```mermaid
xychart-beta
    title "jnotsknab/mux-swarm 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-16"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-10 10 → 2026-12-16 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `fa8e70ef6bcd` · [字段定义](../../DATASET.md)*
