# Agentic-System-Lab/harness-relay

⭐ 78 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 组织维护 · 中文 README

**本地工作区：将多个编码 agent CLI 组成协作团队**

面向 AI-native 用户的本地桌面工作区（macOS/Windows/Linux），把用户已有的编码 agent CLI（Claude Code、Codex、Grok、Antigravity、Copilot、Muse Code 及 OpenCode、Goose、Cline、OpenHands、Pi）编排为一个团队：lead agent 按问题挑选或设计团队模板，各成员以自己的登录与工具运行，消息汇入同一聊天流，可分支、分组、转为多任务项目，支持并行 git worktree、团队检查、长期记忆与自动化。超出用户允许范围的操作需等待批准。提供 GitHub Codespaces 免安装试用。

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

- 编排 11 个编码 agent CLI 于同一本地工作区，使用用户自己的登录与 API key
- lead agent 自动挑选/设计团队（角色、模型、轮次顺序），支持 lead review
- 支持自建 OpenAI 兼容服务器与 ACP 兼容 stdio CLI 接入，含连通性 dry-run 测试
- 多任务项目、并行 worktree、自动化与长期记忆机制

## 适用场景

- 让多个编码 agent CLI 分工协作完成一个发布拆解的多任务项目
- 用自建 vLLM 模型服务器驱动 agent 团队做合同审查
- 按工程、数据、营销、投资等场景工具包开展非编码任务
- 在团队运行中设置受保护路径、提交格式与命令检查

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: Harness Relay in 83 seconds: a local AI team workspace built for AI-native users, powered by the AI CLIs you use. T
> L13: **Built for AI-native users.** A local workspace where the real **Anthropic Claude Code, OpenAI Codex, xAI Grok, Go
> L38: - **Eleven coding agents plus your own ACP harnesses, one local workspace**: the CLIs you already have, with their 

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 50 --> 80
    line [52, 53, 56, 57, 58, 63, 65, 66, 69, 70, 73, 74, 75, 76, 77, 78, 78]
```

2026-12-03 52 → 2027-01-01 78（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `3075624f9363` · [字段定义](../../DATASET.md)*
