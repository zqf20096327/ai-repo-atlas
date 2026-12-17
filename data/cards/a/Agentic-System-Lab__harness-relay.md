# Agentic-System-Lab/harness-relay

⭐ 69 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 个人维护 · 中文 README

**让 12 种编码 agent CLI 组队协作的本地任务助手**

一个本地任务助手：把用户已有的编码 agent CLI（Claude Code、Codex、Grok、Cursor、Antigravity、Copilot、Muse Code，以及 OpenCode、Goose、Cline、OpenHands、Pi 五个开源 agent）组成团队，由 lead agent 针对每个问题挑选或设计团队（角色、模型、轮次顺序），agent 之间以圆桌/并行/接力方式互相对话，回复流式汇入单一聊天。运行时使用用户自己的登录与 API key，提供 git worktree 隔离编辑、权限审批、自动化、长任务重试与恢复机制。提供 macOS/Windows/Linux 桌面应用，也可在 GitHub Codespaces 免安装试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Lead agent 为每个问题从模板中挑选或设计 agent 团队（角色、模型、推理力度、轮次）
- 12 种编码 agent CLI 可混编一队，使用各自的登录、工具与会话
- 圆桌/并行/接力三种协作模式与 @mentions 定向寻址，并行模式各 agent 独立 git worktree
- 自动化支持定时、事件（邮件/PR/CI 失败/文件变更）与 webhook 触发，可跨天追踪目标

## 适用场景

- 并行让多个 agent 分别修复同一 bug，比较 diff 后择一应用
- 接力流程把客户访谈整理成 PRD 并互相质疑完善
- 用自建 vLLM 模型服务器跑合同审查等多 agent 流程
- 设置自动化在每天固定时间跟进逾期发票或准备客户会议简报

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L11: Harness Relay in 83 seconds: a task assistant whose members are the AI CLIs you use. The lead agent designs a team 
> L13: A local task assistant: the real **Claude Code, Codex, Grok, Cursor, Antigravity, Copilot and Muse Code** CLIs, and

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 30 --> 72
    line [33, 35, 38, 41, 42, 43, 47, 48, 52, 53, 56, 57, 58, 63, 65, 66, 69, 69]
```

2026-11-18 33 → 2026-12-17 69（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6f7dad85c0d4` · [字段定义](../../DATASET.md)*
