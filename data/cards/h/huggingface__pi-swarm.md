# huggingface/pi-swarm

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/huggingface/pi-swarm) · 组织维护

**Pi 编码代理扩展：协调者-工作者-验证者团队协作完成编码任务**

Pi 编码代理的扩展，把一个编码任务拆分给一个小团队：协调者、多个工作者和一个验证者，通过本地消息板交接工作。用户批准团队组成后，在原 Pi 会话中监督运行。每个成员是一个 Pi 进程；@mention 唤醒成员，等待中的成员不消耗模型调用；git 仓库内各成员在独立 worktree 工作，提交到 swarm/<run-id>/main 分支；验证者通过后才结束运行。需要 Node.js 22.19+ 与 Pi 1.9+，另含面板、停滞监控、预算/时限设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 协调者-工作者-验证者的多代理分工，消息板 @mention 驱动交接
- git 仓库内每个成员在独立 worktree 工作，主检出不受影响
- 验证者签核后才结束运行，提供停滞成员监控与 triage
- /swarm status 输出成员、token 与成本

## 适用场景

- 让多个代理分工完成一个小型编码任务并互相验证
- 在 git 仓库中并行开发而不弄乱主检出
- 给团队运行设定预算或时限后交给代理执行

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Pi extension that splits a coding task across a small team: a coordinator, workers and a verifier who hand off wor
> L40: - Each member is a Pi process on your session's model, and your session is the coordinator. Members post to a share
> L41: - In a git repository, each member works in its own worktree and lands commits on the branch `swarm/<run-id>/main`,

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/pi-swarm 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 8 --> 44
    line [11, 41]
```

2026-12-18 11 → 2026-12-19 41（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `66f0a4a48a09` · [字段定义](../../DATASET.md)*
