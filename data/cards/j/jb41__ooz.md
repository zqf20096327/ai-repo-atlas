# jb41/ooz

⭐ 11 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/jb41/ooz) · 个人维护

**把 AI agent 当容器运行、可分支派生的本地 CLI 编排器**

ooz 是一个开源 CLI，把 agent harness（Claude Code、Codex、mini-swe-agent、OpenClaw 等）放进沙箱机器中运行，并可像 Docker 容器一样冻结（freeze）、像 git 分支一样 fork 节点；每个 agent 时刻记录为图中节点，含磁盘、聊天历史与成本，可用测试命令（judge）为多个副本打分并从最优继续。本地守护进程保管模型密钥、经代理记录每次模型调用并执行预算控制；agent 间通过 ooz-bridge/MCP 工具通信，支持休眠唤醒与 webhook 触发。需要 Docker（默认后端）与 uv，支持 11 种后端、19 个模型提供商、6 种 harness。0.x 早期版本，接口可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- freeze/fork agent 机器快照为图节点，judge 打分后从最优分支继续
- 本地守护进程持有密钥、代理记录每次模型调用及其成本并执行预算
- 支持 11 种沙箱后端（Docker 默认）、19 个模型提供商、6 种 harness
- 内置类 IRC 的 ooz-bridge 通道供 agent 间通信，兼容 MCP

## 适用场景

- 对同一任务并行运行多个 agent 副本，用测试命令评分择优继续
- 为 agent 运行做成本记录与预算控制
- 让长期运行的 agent 按计划/消息/webhook 休眠唤醒
- 在同一模型上对比不同 harness 的表现

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: `ooz` is an open-source CLI that runs AI agents like Docker containers and forks them like git branches.
> L33: An agent in ooz is a harness — Claude Code, Codex CLI, mini-swe-agent, pi, Hermes, OpenClaw or your own — running t
> L39: - **record** every model call through one proxy: the real keys stay on your computer, every session has a budget, e

## 星数曲线

```mermaid
xychart-beta
    title "jb41/ooz 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-15", "2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 12
    line [3, 8, 10, 11, 11]
```

2026-12-09 3 → 2026-12-24 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c908c5ed629c` · [字段定义](../../DATASET.md)*
