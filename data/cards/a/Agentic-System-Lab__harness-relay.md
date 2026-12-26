# Agentic-System-Lab/harness-relay

⭐ 77 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 组织维护 · 中文 README

**把多个编码 Agent CLI 组队协作的本地工作区桌面应用**

一个本地运行的桌面应用（macOS/Windows/Linux，可在手机打开），将用户已有的 Claude Code、Codex、Grok、Antigravity、Copilot、Muse Code 等真实 CLI 与五个开源编码代理接入同一工作区，由 lead agent 按问题挑选或设计团队、分配角色与轮次顺序，消息流汇入单一会话。支持会话分支、多任务项目、并行 git worktree、权限审批、密钥卡片、长期记忆与自动化；任何超出授权范围的操作需用户批准。模型后端可选自有 API key、OpenAI 兼容服务器或任意 ACP 兼容 stdio CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 11 个编码代理 CLI 与自定义 ACP harness 接入同一本地工作区
- lead agent 按问题自动挑选/设计团队，支持会话分支与多任务项目
- 并行模式下每个代理在独立 git worktree 工作，回复带文件 diff
- 按会话的权限级别、审批卡片与密钥隔离沙箱机制

## 适用场景

- 让多个编码代理并行修 bug 并对比各自的 diff 择优合并
- 把需求拆成多子任务项目并让代理之间互相传递交付物
- 接入自有 vLLM 服务器上的模型做合同审阅等离线任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Built for AI-native users.** A local workspace where the real **Claude Code, Codex, Grok, Antigravity, Copilot an
> L38: - **Eleven coding agents plus your own ACP harnesses, one local workspace**: the CLIs you already have, with their 
> L51: - **You stay in charge**: a permission per chat (read-only, edit, approve for me, full access), approvals in the ch

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 39 --> 80
    line [42, 43, 47, 48, 52, 53, 56, 57, 58, 63, 65, 66, 69, 70, 73, 74, 75, 76, 77]
```

2026-11-27 42 → 2026-12-26 77（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `91307a2cbba1` · [字段定义](../../DATASET.md)*
