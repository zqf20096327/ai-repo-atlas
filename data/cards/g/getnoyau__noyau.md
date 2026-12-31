# getnoyau/noyau

⭐ 34 · JavaScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/getnoyau/noyau) · [官网](https://getnoyau.com) · 组织维护

**自托管的 AI 编码代理统一工作区：多引擎共享记忆与协作**

面向开发者与团队的自托管工作区，可在本地机器运行 25+ 个 AI agent CLI（Claude Code、Codex、Gemini CLI 及任意 ACP agent），提供跨引擎共享记忆、agent 间消息与任务委托、定时任务与带人工审批的持久化工作流。支持多用户、OIDC SSO、Passkeys、Linux 沙箱隔离与审计日志，数据留在本机、零遥测。提供 Web、桌面（deb/AppImage/Windows/macOS）与 Android 客户端，另含插件 SDK、API、MCP server 及 OpenAI/Anthropic 兼容的模型网关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 25+ 个 agent CLI，引擎切换时保留 agent 记忆与上下文
- agent 间消息、任务委托与共享文件，附实时运行地图
- 持久会话、定时任务与带人工审批的持久化工作流
- 多用户服务器：OIDC SSO、Passkeys、Linux 沙箱（bwrap + Landlock）、审计日志

## 适用场景

- 在自托管环境中统一管理团队使用的多种 AI 编码代理
- 让多个 agent 协作完成编码项目并从手机远程审批
- 在 Claude Code 与 Codex 等引擎之间切换而不丢失 agent 记忆

## 场景标签

`Agent 记忆` `模型网关` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6:  For developers, builders and teams — run 25+ AI agent CLIs on your machine with shared memory, GitLab/GitHub/Jira w
> L34: Supported engines: Claude Code, Codex, Gemini CLI, OpenCode, Antigravity, Cursor, Copilot, Kiro, Grok Build, Pi, an
> L84: Noyau pairs a coding workspace with an orchestration layer:

## 星数曲线

```mermaid
xychart-beta
    title "getnoyau/noyau 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-20", "2026-12-31"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-07 33 → 2026-12-31 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `057b6f77ba2f` · [字段定义](../../DATASET.md)*
