# getnoyau/noyau

⭐ 34 · JavaScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/getnoyau/noyau) · [官网](https://getnoyau.com) · 组织维护

**自托管的 AI coding agent 统一工作区：多引擎+共享记忆**

面向开发者与团队的自托管多用户工作区，可在本机运行 25+ 个 AI agent CLI。核心机制包括跨引擎共享记忆（从 Claude Code 切到 Codex 保留上下文）、agent 间消息传递与任务委派、持久会话与定时任务、含人工审批的持久工作流、Git worktree 与 PR 审查、OIDC SSO/Passkeys/Linux 沙箱。提供 Web、桌面（.deb/AppImage/Windows/macOS）与 Android 客户端。AGPL-3.0 许可，不转售 token、零遥测；另有闭源的付费托管服务 Noyau Connect（即将推出）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨引擎共享记忆：切换引擎不丢失 agent 上下文
- 支持 Claude Code、Codex、Gemini CLI、Cursor、Copilot 等 25+ 引擎及任意 ACP agent
- 多用户服务器：角色、OIDC SSO、Passkeys、审计日志、Linux 成员沙箱（bwrap + Landlock）
- 提供 OpenAI/Anthropic 兼容模型网关、插件 SDK、API 与 MCP server

## 适用场景

- 在一台自托管机器上统一管理多个 AI coding agent
- 团队协作使用 agent 并保留共享项目知识与审批流程
- 通过手机 Web/PWA 远程跟进和批准 agent 工作

## 场景标签

`编码 Agent` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The self-hosted workspace for your AI agents.
> L34: Supported engines: Claude Code, Codex, Gemini CLI, OpenCode, Antigravity, Cursor, Copilot, Kiro, Grok Build, Pi, an
> L84: Noyau pairs a coding workspace with an orchestration layer:

## 星数曲线

```mermaid
xychart-beta
    title "getnoyau/noyau 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-20", "2026-12-22"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-07 33 → 2026-12-22 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b0dd630fd129` · [字段定义](../../DATASET.md)*
