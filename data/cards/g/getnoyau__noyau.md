# getnoyau/noyau

⭐ 33 · JavaScript · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/getnoyau/noyau) · [官网](https://getnoyau.com) · 组织维护

**给开发者的自托管 AI 编码 agent 统一指挥台**

面向开发者的自托管工作台，把 25+ 个 AI agent CLI 集中在一台机器上运行：跨引擎共享持久记忆（可在 Claude Code 与 Codex 等引擎间切换而保留上下文）、agent 间消息与任务委派、定时任务与带人工审批的持久工作流、Git worktree 与 PR 审查、多用户角色/OIDC SSO/Passkeys、Linux 成员沙箱（bwrap + Landlock）及零遥测。通过安装脚本或 npx 启动，提供 Web、桌面与 Android 客户端；另有尚未上线的付费托管远程接入服务 Noyau Connect。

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

- 跨引擎共享记忆：切换 agent CLI 时保留知识与上下文
- agent 协作：互相通信、委派任务、共享文件与项目知识
- 多用户服务器：角色、OIDC SSO、Passkeys、审计日志、Linux 沙箱
- 内置 OpenAI/Anthropic 兼容模型网关、插件 SDK、API 与 MCP server

## 适用场景

- 在自有机器或服务器上统一管理多个 AI 编码 agent
- 团队多人共用 agent 工作区并控制访问权限
- 从手机远程查看或审批 agent 的执行结果
- 在 Claude Code、Codex 等引擎间切换而不丢失上下文

## 场景标签

`编码 Agent` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L34: Supported engines: Claude Code, Codex, Gemini CLI, OpenCode, Antigravity, Cursor, Copilot, Kiro, Grok Build, Pi, an
> L84: Noyau pairs a coding workspace with an orchestration layer:

## 星数曲线

```mermaid
xychart-beta
    title "getnoyau/noyau 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-07 33 → 2026-12-11 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `6b2e113ecca4` · [字段定义](../../DATASET.md)*
