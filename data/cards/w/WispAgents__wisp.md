# WispAgents/wisp

⭐ 22 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/WispAgents/wisp) · [官网](https://trywisp.dev/) · 个人维护

**为开发者并行运行与追踪多个编码 agent 的控制室**

面向使用编码 agent 的开发者：在同一界面下并行运行 Claude Code、Codex、Cursor CLI、opencode、Copilot CLI 等已有 agent（使用用户自己的账号与密钥），每个任务在独立 git worktree 中执行。核心机制包括：以 .wisp/ 文件夹声明式配置 agent、工作流与 MCP 服务器；wisp blame 追溯每行代码由哪个任务写入；workflows why/replay 提供运行级调试。提供桌面、手机、TUI、CLI 四种入口，附带 wisp Cloud 与团队 hub。自述处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 并行运行多个编码 agent，每任务独立 git worktree
- 以 .wisp/ 文件夹声明 agent、crew、工作流与 MCP 服务器，plan/apply 审查变更
- wisp blame 追溯每行代码来源，replay 支持无 agent 重放调试
- 桌面/手机/TUI/CLI 四种入口，附云端与团队 hub（SSO/SCIM/审计日志）

## 适用场景

- 同时管理多个编码 agent 的任务与 PR 交付
- 追溯代码库中每行改动由哪个 agent 任务产生
- 把团队的 agent、触发器与工作流作为基础设施部署
- 通过 SSH/浏览器在手机上跟进 agent 任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L20: Wisp Agents (trywisp.dev) runs the coding agents you already use, **Claude Code, Codex, Cursor CLI, opencode, GitHu
> L24: - **Declare.** Your agents, crew, machines, skills, MCP servers, rules and workflows as files in your repo's `.wisp
> L36: Everything works four ways, the **desktop app**, the **phone app**, the **TUI** and the **CLI**, and from your own

## 星数曲线

```mermaid
xychart-beta
    title "WispAgents/wisp 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-23", "2026-12-28"]
    y-axis "stars" 16 --> 23
    line [17, 18, 19, 20, 21, 22, 22]
```

2026-11-29 17 → 2026-12-28 22（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5ea21ee13b7d` · [字段定义](../../DATASET.md)*
