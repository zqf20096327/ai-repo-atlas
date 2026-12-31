# ashlrai/spool

⭐ 89 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ashlrai/spool) · [官网](https://spoolsf.com) · 个人维护

**将现有 coding agent、模型与多台计算机编排为一个团队的任务调度工具**

Spool 是一个本地优先的开源工具（Rust 编写，Tauri 桌面应用），把用户已有的 coding agent、模型账号和多台计算机纳入统一调度：Balancer 按配额剩余情况分配任务，Router 依据历史结果选择模型，Proof 机制要求修复须有可失败测试才被接受，Inbox/Leader 汇总需人工决策的事项与整体状态。支持 Claude Code、Codex 等多种 agent 及 OpenAI 协议本地模型，结果以补丁/分支形式等待用户合并，可经 Telegram、Slack、Discord 或邮件监控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Balancer 按订阅配额到期策略分配任务，自有模型承接剩余工作
- Proof 机制：修复须附带可失败测试才被接受
- 从结果学习哪个模型适合哪类任务的 Router
- 支持 Claude Code、Codex、Devin、Grok Build 等多种 agent 与 Ollama/vLLM 本地模型

## 适用场景

- 把多个 coding agent 订阅的闲置配额用于自己的项目
- 夜间让多个 agent 持续修复问题并经测试验证
- 在多台 macOS/Linux/Windows 计算机间统一调度 agent 任务
- 通过手机或聊天工具远程监控与指挥 agent 工作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: into one. It hands out the work to the agents, models and computers you already have,
> L147: |Agents|Claude Code, Codex, Grok Build, Devin and Antigravity. By their name also Muse Code, Grok Build's former C
> L151: |Models at home|Ollama, and anything that speaks the OpenAI protocol, such as LM Studio or vLLM|

## 星数曲线

```mermaid
xychart-beta
    title "ashlrai/spool 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 97
    line [8, 22, 89]
```

2026-12-28 8 → 2026-12-31 89（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `627d03a2a08b` · [字段定义](../../DATASET.md)*
