# WispAgents/wisp

⭐ 22 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/WispAgents/wisp) · [官网](https://trywisp.dev/) · 个人维护

**为开发者以代码方式声明并并行运行多个编码代理**

Wisp Agents 将开发者已有的编码代理（Claude Code、Codex、Cursor CLI、opencode、Copilot CLI 等）统一编排：代理、技能、MCP 服务器与工作流以文件形式声明在仓库的 .wisp/ 目录，任务各自运行在独立 git worktree 中，并通过 wisp blame/resume 将每行代码归属到写入它的任务。提供桌面应用、手机应用、TUI 与 CLI 四种入口，支持团队 hub、SSO/SCIM 与自托管 Grid。当前为 alpha 阶段；要求至少安装并登录一个编码代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 代理与工作流以 .wisp/ 文件声明，plan/apply 类基础设施式管理
- 每任务独立 git worktree，wisp blame 追溯每行代码由哪个任务写入
- 桌面/手机/TUI/CLI 四种入口，并可经 MCP 由自有代理驱动
- Rust 单二进制运行服务器、CLI、TUI 与内置插件

## 适用场景

- 在仓库中并行运行多个编码代理处理任务
- 追溯代码库中某行由哪个代理任务写入及其指令
- 为团队搭建共享代理与触发器的 hub，接入 SSO/SCIM

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Declare them. Run them anywhere, many at once. Track every line they write, right next to your code. From the deskto
> L20: Wisp Agents (trywisp.dev) runs the coding agents you already use, **Claude Code, Codex, Cursor CLI, opencode, GitHu
> L24: - **Declare.** Your agents, crew, machines, skills, MCP servers, rules and workflows as files in your repo's `.wisp

## 星数曲线

```mermaid
xychart-beta
    title "WispAgents/wisp 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 15 --> 23
    line [16, 17, 18, 19, 20, 21, 22, 22]
```

2026-11-27 16 → 2026-12-26 22（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `49375e46715a` · [字段定义](../../DATASET.md)*
