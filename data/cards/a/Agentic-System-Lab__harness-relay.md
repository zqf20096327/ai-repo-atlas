# Agentic-System-Lab/harness-relay

⭐ 75 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 组织维护

**让多个 AI 编码 CLI 协作组队的本地工作台**

本地桌面应用（macOS/Windows/Linux），将用户已有的 Claude Code、Codex、Grok、Cursor 等七个官方 CLI 与五个开源编码代理接入同一工作区：lead agent 从模板挑选或设计团队（角色、模型、回合顺序），消息以单一流汇总；支持分支回复、并行 git worktree、回合级权限审批、长期记忆、自动化与技能（/）调用。也可接入自有 OpenAI 兼容服务器（如 vLLM）。可通过 GitHub Codespaces 免安装试用。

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

- 一个工作区运行 7 个官方 CLI 与 5 个开源编码代理，可混合组队
- lead agent 自动挑团队、评审回复并支持长期记忆与自动化建议
- 每目录 git 仓库化，并行模式各成员独立 worktree，diff 展示改动
- 自带浏览器/邮件/日历 MCP 工具与共享 Linux 桌面（Cua）

## 适用场景

- 让多个编码 CLI 以团队成员身份协作处理开发任务
- 把发布拆成多子任务项目并行推进
- 在自有 vLLM 模型服务器上运行代理做合同审阅等敏感工作
- 数据诊断、深度研究、营销文案等非代码场景的代理协作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: Harness Relay in 83 seconds: a local AI team workspace built for AI-native users, powered by the AI CLIs you use. T
> L13: **Built for AI-native users.** A local workspace where the real **Claude Code, Codex, Grok, Cursor, Antigravity, Co

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 35 --> 78
    line [38, 41, 42, 43, 47, 48, 52, 53, 56, 57, 58, 63, 65, 66, 69, 70, 73, 74, 75]
```

2026-11-24 38 → 2026-12-23 75（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `a92e1f8833a3` · [字段定义](../../DATASET.md)*
