# wippyai/bee

⭐ 10 · Lua · MIT · 推送 2026-12-11 · [GitHub](https://github.com/wippyai/bee) · [官网](https://bee.wippy.ai) · 组织维护

**给开发者集中托管和编排多个编码 agent 的工作区**

Bee 是一个持久化的分布式工作区，运行在 Wippy 运行时上，把 Claude Code、Codex、Antigravity、Grok、Muse、OpenCode 等编码 agent 作为会话管理，各自有独立终端窗口，窗口关闭后会话继续运行。核心机制包括：作用域 MCP 服务器让 agent 驱动其他 agent、按需生成带 SQLite 数据库和 Lua 测试的 Wippy 应用、权限审批队列 Needs you、跨机器 hive 组网（LAN/Tailscale/WSL）。提供 Linux/macOS 单二进制安装，也可 Docker 运行。README 声明为 alpha 软件，契约可能在版本间变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 六种编码 agent 作为会话在统一桌面中运行，关窗后继续工作
- 作用域 MCP 服务器支持 agent 互相开启会话、派发任务并持久化对话
- 应用按需申请精确权限，集中经 Needs you 审批一次
- bee hive 命令跨机器组网，应用安装需各机器自行批准

## 适用场景

- 在同一个工作区里同时运行和调度多个编码 agent
- 让 agent 为项目构建带数据库和测试的内部小工具并审批其权限
- 把多台开发机的 agent 接入一个 hive 统一管理

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: Bee is a persistent workspace your coding agents extend, built on the
> L28: - **Every coding agent in one workspace:** Claude Code, Codex, Antigravity, Grok, Muse and OpenCode run as sessions
> L29: - **Agents drive agents:** a scoped MCP server lets any agent open other agents' sessions, send them work, wait for

## 星数曲线

```mermaid
xychart-beta
    title "wippyai/bee 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-17", "2026-12-20"]
    y-axis "stars" 3 --> 11
    line [4, 10, 10]
```

2026-10-18 4 → 2026-12-20 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `71348e3cbd8b` · [字段定义](../../DATASET.md)*
