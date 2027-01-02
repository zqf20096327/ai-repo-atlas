# ebibibi/ebi-agent-chat-relay

⭐ 69 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护

**一个控制台统一并行运行与监督 Claude Code、Codex 等编码 agent**

一个编码 agent 编排中继：提供 Web 控制台（支持 Entra ID/Google/OIDC/passkeys 登录）及 Discord、Microsoft Teams 前端，一个进程可同时服务多个前端。支持并行运行 Claude Code、OpenAI Codex、本地模型、pi CLI 与 AG-UI agent，可在线程中途切换 harness；管理 agent 将任务委派给更便宜模型的子 agent。每个会话在独立 git worktree 中工作避免冲突。附带本地 CPU 匿名化（约 3 GB 检测器）、目标管理与定时自动化。控制台为可选组件，需设置端口才启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多前端：Web 控制台、Discord、Microsoft Teams 可同进程并行服务
- 多 harness：Claude Code、Codex、本地模型、pi CLI、AG-UI，可中途切换且会话保留
- 每个会话独立 git worktree，多 agent 并行不互相覆盖
- 本地 CPU 匿名化：替换敏感名称后再发送给模型

## 适用场景

- 在一个界面同时监督多个编码 agent 的线程
- 让强模型当管理者、便宜模型做执行的委派工作流
- 在客户文档上使用 agent 时要求名称不出本机

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L10: AG-UI agents side by side — and talk to them wherever you like: a dedicated web console on your
> L85: |🔀 **Multi-harness**|Claude Code, OpenAI Codex, a local model, the pi CLI or any AG-UI agent — pick one per convers

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 67 --> 70
    line [68, 69, 69]
```

2026-12-04 68 → 2027-01-02 69（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `77410263fe68` · [字段定义](../../DATASET.md)*
