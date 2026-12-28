# ebibibi/ebi-agent-chat-relay

⭐ 68 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护

**通过网页控制台/Discord/Teams 并行运行多个编码 agent 的中继**

Ebi Agent Chat Relay 是一个编码 agent 中继与控制台：一个进程同时服务 Web 控制台、Discord 和 Microsoft Teams 前端，运行 Claude Code、OpenAI Codex、本地模型、pi CLI 及 AG-UI agent，可在会话中切换后端并保留对话。管理 agent 可向更便宜模型的子 agent 委派任务；每个会话在独立 git worktree 中工作以避免并行冲突。控制台按待办状态排序线程、发送决策卡、显示配额与上下文占用；支持 passkeys/Entra ID/OIDC 登录与本地匿名化处理（CPU 上运行，无需 GPU）。Python 3.12+，MIT 许可。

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

- 一个进程同时服务 Web 控制台、Discord、Teams 三个前端
- 支持 Claude Code、Codex、本地模型（Ollama 等）、pi、AG-UI 六种后端，可中途切换
- 管理/子 agent 委派与按会话独立 git worktree 隔离
- 本地匿名化：名称在发送前替换，检测器在 CPU 上运行约 3GB

## 适用场景

- 在同一界面同时监督多个编码 agent 线程
- 让强模型管理任务、把执行交给已订阅的便宜模型
- 客户数据不出本机的前提下使用模型处理文档
- 在 Teams 租户内让团队成员接入 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L79: |🔀 **Multi-harness**|Claude Code, OpenAI Codex, a local model, the pi CLI or any AG-UI agent — pick one per convers
> L179: |Frontend × backend|Claude Code|OpenAI Codex|Local (Ollama etc.)|pi|AG-UI|Antigravity|

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-11-29 68 → 2026-12-28 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2694f75dc6b4` · [字段定义](../../DATASET.md)*
