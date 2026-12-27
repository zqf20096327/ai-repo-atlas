# Agentic-System-Lab/harness-relay

⭐ 77 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 组织维护 · 中文 README

**本地工作区：把多个编码 agent CLI 组成协作团队**

一个本地桌面工作区，将 Claude Code、Codex、Grok、Antigravity、Copilot、Muse Code 等 CLI 及 OpenCode、Goose、Cline、OpenHands、Pi 五个开源编码 agent 接入同一界面协同工作。机制上由 lead agent 按任务挑选或设计团队（角色、模型、轮次），各 agent 使用用户自己的登录与 API key 运行，输出汇入单一聊天流；支持 git worktree 隔离、权限分级、审批卡与密钥卡。超出权限的操作需用户批准。提供 macOS/Windows/Linux 桌面应用，也可在 GitHub Codespaces 免安装试用。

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

- 接入 11 个编码 agent CLI/开源 agent 与自定义 ACP harness 到同一工作区
- lead agent 自动挑选或设计团队并做 lead review
- 并行模式下每个 agent 在独立 git worktree 工作，回复带 diff
- 按聊天的权限分级、审批与密钥隔离机制

## 适用场景

- 让多个编码 agent 分工并行完成一个发布拆解项目
- 用自有 vLLM 服务器上的模型跑合同审查等任务
- 把数据诊断、深度研究、营销文案等工作交给 agent 团队

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Built for AI-native users.** A local workspace where the real **Claude Code, Codex, Grok, Antigravity, Copilot an
> L15: For each task or question, a lead agent picks a team from your templates (or adapts one, or designs a new one); the

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 20 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 39 --> 80
    line [42, 43, 47, 48, 52, 53, 56, 57, 58, 63, 65, 66, 69, 70, 73, 74, 75, 76, 77, 77]
```

2026-11-28 42 → 2026-12-27 77（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `627592cf4985` · [字段定义](../../DATASET.md)*
