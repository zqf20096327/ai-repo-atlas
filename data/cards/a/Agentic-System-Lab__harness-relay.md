# Agentic-System-Lab/harness-relay

⭐ 70 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 组织维护 · 中文 README

**本地多 agent 协作工作台：编排各 coding agent CLI 组队干活**

面向 AI-native 用户的本地桌面工作台（macOS/Windows/Linux），将 Claude Code、Codex、Grok、Cursor、Copilot 等专有 CLI 与 OpenCode、Goose、Cline、OpenHands、Pi 五个开源 coding agent 编排成一个团队：lead agent 依模板选组、分配角色与轮次，流式汇入单聊天。提供任务拆分为多子任务项目、并行 git worktree、团队检查、长期记忆、自动化、令牌用量统计、审批与密钥卡片，并自带浏览器、邮件、日历与每目录一台 Linux 虚拟桌面。运行需用户自己的 CLI 登录或 API key，权限外操作需审批。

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

- 编排 7 个专有 agent CLI 与 5 个开源 coding agent 在本地组队协作
- lead agent 自动选组/设计团队，支持回合制、roundtable/parallel/relay 与 @mentions
- 每工作目录独立 git 仓库与并行 worktree，回复带 diff 与 lead review
- 自带浏览器/邮件/日历（MCP server）、密钥卡片与每目录 Linux 桌面（Cua）

## 适用场景

- 把一次发版拆成多个依赖子任务并行推进
- 多 agent 对照竞品页面写营销文案、做深度研究并溯源
- 在自建 vLLM 模型服务上做合同 redline 等敏感文档处理
- 审批制下让 agent 团队改代码并跑 npm test 等团队检查

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Built for AI-native users.** A local workspace where the real **Claude Code, Codex, Grok, Cursor, Antigravity, Co
> L15: For each task or question, a lead agent picks a team from your templates (or adapts one, or designs a new one); the

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 32 --> 73
    line [35, 38, 41, 42, 43, 47, 48, 52, 53, 56, 57, 58, 63, 65, 66, 69, 70]
```

2026-11-19 35 → 2026-12-18 70（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ca0be0c274a6` · [字段定义](../../DATASET.md)*
