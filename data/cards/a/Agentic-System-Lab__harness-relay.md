# Agentic-System-Lab/harness-relay

⭐ 53 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 组织维护 · 中文 README

**本地任务助手：编排12种编码代理组队协作解决任务**

一个本地桌面任务助手，将用户已装的编码代理 CLI（Claude Code、Codex、Grok、Cursor、Antigravity、Copilot、Muse Code）与五个开源代理（OpenCode、Goose、Cline、OpenHands、Pi）组合成团队。每个问题由 lead agent 挑选或设计团队模板，代理按 roundtable/parallel/relay 规则轮流对话，通过用户自己的登录与工具运行，输出流式汇入单一聊天。支持 git 工作树隔离编辑、按聊天权限审批、定时/事件触发的自动化、内置浏览器与邮件日历 MCP 工具，以及一键发布到 Render/Neon。提供 GitHub Codespaces 免安装试用。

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

- 接入 12 种编码代理 CLI，可混合编队并互相对话
- lead agent 为每个问题挑选或设计团队（角色、模型、回合顺序）
- git worktree 隔离的并行编辑与 diff 审查
- 定时/文件/PR/CI 事件触发的自动化与 webhook

## 适用场景

- 让多个代理并行修 bug 后挑最好的 diff 应用
- 把客户访谈、财报对账等文档交给代理团队接力处理
- 用自有 vLLM 模型服务器跑代理团队审改合同
- 定时自动化跟进逾期发票或监控告警分诊

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: A local task assistant: the real **Claude Code, Codex, Grok, Cursor, Antigravity, Copilot and Muse Code** CLIs, and
> L15: For each question, a lead agent picks the team from your templates (or adapts one, or designs a new one); the team 

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 23 --> 55
    line [25, 27, 31, 33, 35, 38, 41, 42, 43, 47, 48, 52, 53]
```

2026-11-12 25 → 2026-12-07 53（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `5b6441b39bcb` · [字段定义](../../DATASET.md)*
