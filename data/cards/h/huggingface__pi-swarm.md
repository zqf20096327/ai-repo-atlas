# huggingface/pi-swarm

⭐ 100 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/huggingface/pi-swarm) · 组织维护

**Pi 扩展：在消息板上协作的多 agent 编程团队**

面向 Pi 编码 agent 的扩展，把一个编码任务拆分给小型团队：协调者、若干 worker 与一个验证者，通过本地共享消息板交接工作。用户先由当前会话模型提出团队方案并按 Enter 批准，之后每个成员是独立的 Pi 进程；git 仓库内各成员在自己 worktree 工作、提交到 swarm 分支，非 git 环境按子文件夹隔离并在结束时汇总。提供 /swarm 系列命令查看状态、成本、停止成员等。需 Node.js 22.19+ 与 Pi 1.9+。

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

- 协调者/worker/验证者的团队分工与共享消息板交接机制
- git 仓库内每个成员独立 worktree，主 checkout 不受影响
- @mention 唤醒成员，等待中的成员不消耗模型调用
- /swarm status 查看成员、token 与成本，支持预算与时间限制设置

## 适用场景

- 把一个编码任务拆给多个并行 agent 协作完成
- 在 git 项目中让团队分支产出、自己 checkout 保持不动
- 对 agent 运行设置预算或时间上限并监控停滞成员

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Pi extension that splits a coding task across a small team: a coordinator, workers and a verifier who hand off wor
> L39: - `/swarm <goal>` asks your session's model for a plan: the members and their briefs. Nothing runs until you press 

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/pi-swarm 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 108
    line [11, 41, 58, 65, 72, 81, 86, 89, 91, 93, 100, 100]
```

2026-12-18 11 → 2027-01-01 100（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8801c80f9a36` · [字段定义](../../DATASET.md)*
