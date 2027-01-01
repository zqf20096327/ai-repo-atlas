# ebibibi/ebi-agent-chat-relay

⭐ 69 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护 · 中文 README

**一个控制台统一运行与监督多个编码 agent 的中继工具**

以单一 relay 进程统一接入 Claude Code、OpenAI Codex、本地模型、pi CLI 与 AG-UI agent，通过 Web 控制台、Discord、Microsoft Teams 三种前端下发指令并查看会话；支持 manager/worker 委派、按会话切换 harness、git worktree 隔离并行会话、6.1 版本加入本地匿名化处理（CPU 上运行检测器，约 3 GB）、目标管理与决策卡片交互。前端可选，未设置 CCDB_CONSOLE_PORT 时不监听。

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

- 三种前端（Web 控制台/Discord/Teams）共用同一 relay 与会话
- manager agent 在强模型上委派子 agent 到低成本模型
- 每个会话独立 git worktree，多 agent 并行互不冲突
- 本地匿名化：发送前在本地替换人名并回填

## 适用场景

- 在手机或聊天软件上随时回复被阻塞的编码 agent
- 让强模型管理任务、把琐事派给便宜模型执行
- 多 agent 共享一个代码库并行工作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L79: |🔀 **Multi-harness**|Claude Code, OpenAI Codex, a local model, the pi CLI or any AG-UI agent — pick one per convers
> L176: agent, and one relay process can serve several frontends at once

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 67 --> 70
    line [68, 69, 69]
```

2026-12-03 68 → 2027-01-01 69（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `481dbfe7994d` · [字段定义](../../DATASET.md)*
